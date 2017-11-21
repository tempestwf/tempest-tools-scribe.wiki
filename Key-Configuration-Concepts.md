This section describes the key concepts that Scribe configurations use.

# Extendability

All Scribe configs are extendable. This extendibility means that any block in your config can extend 1 or more blocks elsewhere in the config.

To make a block of your configuration extend another block/s include an 'extends' key. This key's value should be an array, which each element in the array is a string path to another block of the config.

This functionality is handled internally by the Tempest Tools Array Helper functionality:

[ArrayHelpers](https://github.com/tempestwf/tempest-tools-common/wiki/ArrayHelpers)

Here is the simple example of the Tempest Tools Common Docs for blocks of an array that extend other blocks.

```
[
  'base'=> [
  'extends'=>[]
  ],
  'one'=> [
    'extends'=>[':base']
  ],
  'two'=> [
    'extends'=>[':one']
  ],
  'three'=> [
    'extends'=>[':two', ':four']
  ],
  'four'=> [
  'extends'=>[]
  ]
]
```

# Contextual Config

Scribe configs are contextual -- this means that the config block that is pulled and implemented for Scribe features can change depending on what context is set for the request.

Contexts are set on routes, but these trickle down into the Scribe code and passed to the init method of Scribe components.

The Init methods take a path and a fallback. The path is a list of keys in the config to go through to pull the proper block for the request; the fall back is an alternate path that can be used in place of the main path that as passed.

This functionality allows your Scribe components to behave completely differently depending on the context of the request.

Contexts can be anything you like; often they refer to the access level the request expects. For instance, a "guest" context request means that the config that is pulled for the Scribe components is out that should be used for guest users.

You also could have a context for when an API is being accessed from the web vs a mobile device, and, etc.

Another common context is when you are accessing a resource (generally it's index), but you are accessing it through a parent resource -- for instance getting a list of albums owned by a user.

The skeleton application has examples of many contexts being used.

[tempest-tools-skeleton](https://github.com/tempestwf/tempest-tools-skeleton)

The simplest way to deal with contexts is put them at the top level key in a config, and then reference that top-level key in the route that will be accessing the Scribe components in question.

For instance, this config for a Role Entity has 3 contexts (default, superAdmin, testing):

```
**
 * @return array
 */
public function getTTConfig(): array
{
	return [
		'default'=>[
			'read'=>[
				'permissions'=>[
					'allowed'=>false
				]
			]
		],
		'superAdmin'=>[
			'extends'=>[':default'],
			'read'=>[
				'permissions'=>[
					'allowed'=>true
				]
			]
		],
		// Below here is for testing purposes only
		'testing'=>[]
	];
}

```

You then would specify which context should be used for any given route:

```
$api->version(
    'V1',
    [
        'middleware' => ['basic.extractor', 'prime.controller', 'acl'],
        'provider'   => 'V1',
        'permissions' => [ArrayExpressionBuilder::template(PermissionsTemplatesConstants::URI)],
        'ttPath'=>['superAdmin'],
        'ttFallback'=>['default'],
        'configOverrides'=>[],
    ],
    function () use ($api)
    {
        $api->resources([
            '/contexts/super-admin/users'=> UserController::class,
            '/contexts/super-admin/permissions'=>PermissionController::class,
            '/contexts/super-admin/roles'=>RoleController::class
        ]);
    }
);
```

# ArrayExpressions

Anywhere you can put a value in a Scribe config you could instead use an ArrayExpression. ArrayExpressions are objects which Scribe will internally parse to produce a value. Some of the uses of ArrayExpressions are as follows:

*Reference anything in the shared array helper via a path -- allowing entries in your config that point to other data you have stored.
*Return strings based on a template -- the template uses path placeholders to reference other data in your shared array helper.
*Return the result of a Closure -- any array value can be the result of a Closure, allowing you to process at runtime what the value of the array key should be. Closures are automatically passed a wealth of data allowing your code to make well informed decisions about what data to return.

For a guide on ArrayExpressions see the Tempest Tools Common docs:

[ArrayExpressions](https://github.com/tempestwf/tempest-tools-common/wiki/ArrayExpressions)

# Shared array space

When you use an ArrayExpression to reference a "path", you will be setting up your Scribe configs to read data from a shared ArrayObject which your Scribe components share.

These objects provide normalized data about the current request and act as a simple conduit for storage of information that multiple Scribe Components (Such as the Controler, the Repositories, and Entities) will need to be able to access.

The shared ArrayObjects are by default populated by a Middleware you apply to the route, but custom data can be stored there as well.

See the Tempest Tools Common Docs for more details:

[ArrayHelpers](https://github.com/tempestwf/tempest-tools-common/wiki/ArrayHelpers)
[Laravel-Request-Extractor-Documentation](https://github.com/tempestwf/tempest-tools-common/wiki/Laravel-Request-Extractor-Documentation)
# Descriptive Array Keys

In some of the configs in Scribe, you will find that the key for entry in the array is simply descriptive.

For instance here is an example of a key used from a config that builds a query for index actions:

```
'select'=>[
	'standardSelect'=>'partial u.{id, name, address, job}'
],
```

The key "standardSelect" is just a note to the developer about what this part of the query is for.

It has an important second use however, it means that when you extend this config block you can override that piece of the config. For instance, you could disable that part of the select all together:

```
'select'=>[
	'standardSelect'=>null
],
```

Or you could modify it:

```
'select'=>[
	'standardSelect'=>'partial u.{id, name, address}'
],
```

These are the reasons that such descriptive keys are used.

# “Permissive” permissions

Config blocks in Scribe often let you set a default value for unspecified blocks underneath it.

Let's say for instance you want to let a front-end request be able to filter the results of an index action with every operator except "like". In most configuration systems you would have to set a flag for every type of operator implicitly, but with Scribe you can simply tell the config block that it should assume the value for any permission not listed is either true or false.

For instance, in this example, you can only filter the username field from the front end if you are using an operator of "eq" (equals):

```
'permissions'=>[
	'where'=>[
		'fields'=>[
			'username'=>[
				'permissive'=>false,
				'operators'=>[ 
					'eq'=>true
				]
			]
		]
	]
]
```

Permissive settings are always assumed to be "true" unless you specify other words, so for the inverse of the above example (where you can use every operator that isn't "eq" you would use the block:

```
'permissions'=>[
	'where'=>[
		'fields'=>[
			'username'=>[
				'operators'=>[ 
					'eq'=>false
				]
			]
		]
	]
]
```

# Settings blocks

In the Scribe configs, in many places you can put a block with a key of "settings". In settings 4 optional sub-blocks can generally be placed:

## setTo

Used in Entity Configs, setTo blocks are used to set a value to what you specify in the config. For instance, let's say a user is making a request to create a resource that has a field which points to a userId. You could use a setTo block to force the resulting resource to point to a different userId than the one specified.

Here is an example of forcing the name of a resource to always be set to "foo" regardless of what the user requested:

```
'setTo'=>[
	'name'=>'foo',
],
```
## enforce

Enforce blocks are used to validate user input, to make sure what they entered matches with what you want them to have entered. It is a bit like setTo except instead of overriding what the user entered it throws an exception (which is preferred, because it doesn't lead to unexpected results the way that the setTo feature can).

If the enforce setting is applied to a field on an Entity that is an association, instead of a scalar value, an array should be used. This array will compare each key in the array to the values which are attempting to be set on the association.


Example -- name passed to a field must be foo:

```
'settings'=>[
	'enforce'=>'foo'
],
```


Example -- name passed to an association must be foo:

```
'settings'=>[
	'enforce'=>[
		'name'=>'foo'
	]
],
```
## Closure

A "closure" key should contain a closure. This closure should be called to verify if the required action should take place. Return false from the closure and an exception will automatically be thrown stopping the execution of the request.

Use this for custom validation/verification rules that need to be custom and can't go in the validator.

Closures are passed a wealth of data they can use to make their decisions. A separate section of this documentation will explain what closures defined in different places will receive as arguments to make their decisions.

Here is a closure that returns false every time:

```
'settings'=>[
	'closure'=>function () {
		return false;
	}
]
```


## Mutate

Mutate blocks take closures which instead of returning true or false, return modified versions of the data that was passed to them. For instance, a mutate block can be placed on a field, this block will then receive information about the field, and can decide to return a different value than the one passed -- this new value will then be used instead of the one that was passed.

Example -- here is a mutate block that sets a field value to "foobar".

```
'settings'=>[
	'mutate'=>function () {
		return 'foobar';
	}
]
```

# Allowed

In many places in the configs, you will see an "allowed" key. This pretty self-explanatory -- if set to false it denotes that the type of action it is applied to is not permitted for this config context. An exception will be thrown if a front-end request attempts to do something that is not allowed.

Example -- no create actions allowed:

```
'create'=>[
	'allowed'=>false
]
```
# More Reading

These are the configuration concepts that you will see in more than 1 type of Scribe config, however more specific configuration concepts can be found through out the documentation relating to different types of configurations.

