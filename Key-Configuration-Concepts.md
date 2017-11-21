This section describes the key concepts that Scribe configurations use.

# Extendability

All Scribe configs are extendable. This means that any block in your config, can extend 1 or more blocks elsewhere in the config.

To make a block of your configuration extend another block/s include an 'extends' key. This key's value should be an array, which each element in the array is a string path to another block of the config.

This is handled internally by the Tempest Tools Array Helper functionality:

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

The Init methods take a path and a fallback. The path is a list of keys in the config to go through to pull the proper block for the request, the fall back is an alternate path that can be used in place of the main path that as passed.

This allows your Scribe components to behave completely differently depending on the context of the request.

Contexts can be anything you like, often they refer to the access level the request expects. For instance, a "guest" context request means that the config that is pulled for the Scribe components is out that should be used for guest users.

You also could have a context for when an api is being accessed from the web/vs a mobile device, and or etc.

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

# Descriptive Array Keys

In some of the configs in Scirbe you will find that the key for entry in the array is simply descriptive.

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

Let's say for instance you want to let a front-end request be able to filter the results of an index action with every operator except "like". In most configuration systems you would have to implicetly set a flag for every type of operator, but with Scribe you can simply tell the config block that it should assume the value for any permission not listed is either true or false.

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