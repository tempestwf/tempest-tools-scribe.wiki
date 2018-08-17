# Control over what is returned from your Create/Update/Delete actions.

Scribe has configurations combined with options passed from the front end allow you to control what data is returned about the entities that were affected by your request.

You don't have to both with making custom Transformer classes (unless you want to -- in which case you can easily inject your own transformer into the controller), it is all handled by configurations in the Entity, Controller, and options passed from the front end.

# Making your Controllers Scribe Ready

A Scribe Controller must extend "TempestTools\Common\Laravel\Controller\BaseControllerAbstract", or in the Skeleton application it should extend "App\API\V1\Controllers\APIControllerAbstract".

Additionally, it must have a method to return a Scribe config for the Repository.

```
public function getTTConfig(): array
{
  return [];
}
```

You may also modify the __construct method to switch out what transformer is used by default for POST, PUT and DELETE methods.

```
public function __construct(AlbumRepository $repo, ToArrayTransformer $arrayTransformer)
    {
        $this->setRepo($repo);
        $this->setTransformer($arrayTransformer);
        parent::__construct();
    }
```

As with all Scribe configs, the top level keys of the config will refer to contexts, and the second level of the config will refer to modes.

Scribe controller configs are context sensitive. See here for more details.

[Contextual,-Extendable-Configurations-and-More](https://github.com/tempestwf/tempest-tools-scribe/wiki/Contextual,-Extendable-Configurations-and-More)

[Key-Configuration-Concepts](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts)

Scribe Controllers can be generated from the command line using the Skeleton application with the following command:

```
php artisan make:tempest-tools-controller {controller name} {repository name} '{namespace}'
```

For example:

```
php artisan make:tempest-tools-controller TestController TestRepository 'App\API\V1'
```

The command line tool dumps the new controllers above the correct directory in the Skeleton app and you will need to move them to the correct place.

# Config modes

Config modes in the config, relate to the whether the controller is being accessed via one of the following methods "GET", "POST", "PUT" or "DELETE".

# Controller Config Options

Controllers use standard Scribe config options, such as being contexted sensitive and extendable. Here is a list of controller specific config options which go in the config right below the mode block.

## transaction (boolean, Default to false.)

Whether or not additional transactions should be started at the controller level. This is useful if you mean to call more than 1 repo in the controller using events.

## overrides (array, Optional)

Overrides passed to the repo that will override the default options set on the repo. This is to say, if you set options on a repo, you can set options at the controller level that will override the options stored at the repo level.

## transformerSettings (array, Optional)

Settings to be passed to the transformer, generally toArray type settings.

[Setting-Up-Your-Entities#toarray-array-optional](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-Up-Your-Entities#toarray-array-optional)

This block helps control the default behavior of converting entities to arrays after a POST, PUT, or DELETE method is called.

The following options may be placed in the transfomerSettings block.

* *defaultMode* -- ("create" | "read" | "update" | "delete" | null, Defaults to 'read') This is the mode that will be initiated on the entity if no mode is currently active on the entity being transformed
* *defaultArrayHelper* -- (\TempestTools\Common\Contracts\ArrayHelperContract | null)  If no array helper is set for the entity already this one will be used.
* *defaultPath* -- (array|null)  A contextual config path. If no path is set for the entity already this will be used
* *defaultFallBack* -- (array|null)  A contextual config path. If no fall back is set for the entity already this will be used
* *force* -- (boolean|null, Defaults to false) If true then the entity will be forced to use the path, mode, fall back and array helper that you are setting as defaults, regardless of if the entity has their own already.
* *store* -- (boolean|null, Defaults to true) Whether or not the toArray result should be stored to be used again if toArray is called again. This is on by default because it saves the toArray from being recomputed if called more than once, therefore offering a very small boost in performance.
* *recompute* -- (boolean|null, Defaults to false) Whether or not to recompute toArray, even if one was previously stored.
* *useStored* -- (boolean|null, Defaults to true) Whether or not to use a previously stored toArray result if one is found. If false then it will return a freshly generated result.
* *frontEndOptions* -- (array|null)  Options passed from the front end with the request, you may set these on the controller as defaults if you like but they will be overridden by data passed from the front end.

## resourceIdConversion (array, Optional)

This lets you set up resource ids passed in the url that are automatically converted to placeholders in the filter from the front end. This is useful for filtering a query semi-automatically based on the resource ids in the url path.

For info on filters see here: [How-to-Make-Requests-from-the-Frontend#filterable-index-actions](https://github.com/tempestwf/tempest-tools-scribe/wiki/How-to-Make-Requests-from-the-Frontend#filterable-index-actions)

In other words, if you had a url that looked like: 

```/users/{user}/albums```

This option gives you an easy way to convert the value passed into {user} into a placeholder that will be placed in the index query.

The config block to do the conversion might look like this:

```
'user/users'=>[
	'GET'=>[
		'resourceIdConversion'=>[
			'user'=>'userResourceId'
		]
	],
],
```

Note that the key in the resourceIdConversion array corresponds to the resource placeholder in the url, and the value is the name of the MySQL placeholder you will use in your query.

Now resource id will be automatically converted to a front end filter of: placeholder_userResourceId={user}.

You can then put that placeholder in a query in your repository config to filter for rows owned by that user.

# Example of Full Controller Config

```
$controllerConfig = [
    '<string>'=>[ // Context keys may be layered as deep as you like. They are part of the contextual config nature of Scribe. See documentation for more details.
        '<"GET" | "POST" | "PUT" | "DELETE" >'=> [ // GET, POST, PUT, DELETE. Corresponds to the request method used
            'extends'=>'<array|null>', // Optional. An array of string paths to extend from else where in the array. The values from array at the paths specified will be used as defaults for for the config.
            'transaction'=>'<boolean|null>', // Defaults to false. Whether or not an additional transactions should be started at the controller level. This is useful if you mean to call one more than 1 repo in the controller using events.
            'overrides'=>['<array|null>'], // Optional. Overrides passed to the repo that will override the default options set on the repo.
            'transformerSettings'=>[ // Optional. Can be null to disable the block. Settings to be passed to the transformer, generally toArray settings. Tested in testToArrayArrayStorage and as part of all transformation tests
                'defaultMode'=>'<"create" | "read" | "update" | "delete" | null>', // Defaults to 'read'. This is the mode that will be initiated on the entity if no mode is currently active on the entity being transformed
                'defaultArrayHelper'=>'<\TempestTools\Common\Contracts\ArrayHelperContract | null>',// Optional.  If no array helper is set for the entity already this one will be used.
                'defaultPath'=>'<array|null>',// Optional.  A contextual config path. If no path is set for the entity already this will be used
                'defaultFallBack'=>'<array|null>', // Optional.  A contextual config path. If no fall back is set for the entity already this will be used
                'force'=>'<boolean|null>', // Defaults to false. If true then the entity will be forced to use the path, mode, fall back and array helper that you are setting as defaults, regardless of if the entity has there own already.
                'store'=>'<boolean|null>', //Defaults to true. Whether or not the toArray result should be stored to be used again if toArray is called again.
                'recompute'=>'<boolean|null>', // Defaults to false. Whether or not to recompute toArray, even if one was previously stored.
                'useStored'=>'<boolean|null>', // Defaults to true. Whether or not to use a previously stored toArray result if one is found. If false then it will return a freshly generated result.
                'frontEndOptions'=>'<array|null>', // Optional.  Options passed from the front end with the request, you may set these on the controller as defaults if you like but they will be overridden by data passed from the front end.
            ],
            'resourceIdConversion'=>[ // Optional. This lets you set up resource ids passed in the url that are automatically converted to placeholders in the filter from the front end. This is useful for filtering a query semi automatically based on the resource ids in the url path. Tested in testAlbumController
                '<string>'=>'<string|null>'// Placeholder as it appear in the url string.  If null then the placeholder will not be generated, other wise it will be converted to a placeholder with the name of value
            ]
        ]
    ]
];
```