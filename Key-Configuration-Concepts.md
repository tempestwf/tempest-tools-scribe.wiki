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

