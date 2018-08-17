# Making an Entity Scribe Ready

To use Scribe functionality Entities must extend: "TempestTools\Scribe\Laravel\Doctrine\EntityAbstract"

Scribe Entities work like normal Doctrine Entities but with additional functionality and convenience features built into them.

The additional Entity features are meant to be used with a Scribe extended Repository but can be used on their own as well.

The key difference when using Scribe is that your Entities will be automatically accessed by a Scribe Repository, calling the Entities methods to manipulate the Entity, as well as validating what data can be stored on the Entity, and etc.

You also can use the Scribe functionality applied to your entities, outside a repository, however, if you prefer.

[Using-Scribe-without-a-Controller#use-an-entity-by-itself](https://github.com/tempestwf/tempest-tools-scribe/wiki/Using-Scribe-without-a-Controller#use-an-entity-by-itself)

For more information on Contextual Configs see:

[Contextual,-Extendable-Configurations-and-More](https://github.com/tempestwf/tempest-tools-scribe/wiki/Contextual,-Extendable-Configurations-and-More)

[Key-Configuration-Concepts](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts)


To make an Entity work with Scribe it needs a Scribe config. This config is an array that will be returned by a method on your entity. Like so:

```
public function getTTConfig(): array
{
  return [];
}
```

Ideally, it should have a default context and placeholders for each mode.

```
public function getTTConfig(): array
{
	return [
		'default'=>[
			'create'=>[
			],
			'update'=>[
				'extends'=>[':default:create'],
			],
			'delete'=>[
				'extends'=>[':default:create'],
			],
			'read'=>[
				'extends'=>[':default:create']
			],
		],
	];
}
```
This section will describe what to put in your config in order to control the behavior of the Entity.

## Modes
The top-level keys in the returned array are generally the Config Contexts. The next key down relates to the mode that the Entity is being accessed in.

There are 4 modes:

* **create** -- this means a new Entity is being created.
* **read** -- this means the Entity is being retrieved but is not being modified.
* **update** -- this means the Entity is being retrieved from the database and modified.
* **delete** -- this means the Entity is being retrieved from the database and deleted.

Using configuration Extendability the modes can inherit from each other. This is useful because very often you will want functionality to be shared by more than 1 mode.

## settings (array, Optional)

The settings key can be applied in 2 places, at the level right below the mode, and or individually on each field.

In order for the settings that are applied at the level just below the mode to be able to run, you need to make you're entity is able to use LifeCycleCallbacks.

To do this just add a @ORM\HasLifecycleCallbacks block to your comments above the classname -- like so:

```
/**
 * @ORM\Entity(repositoryClass="App\API\V1\Repositories\AlbumRepository")
 * @ORM\Table(indexes={@ORM\Index(name="name_idx", columns={"name"}),@ORM\Index(name="releaseDate_idx", columns={"release_date"})})
 * @ORM\HasLifecycleCallbacks
 */
class Album extends EntityAbstract
{
```

Settings have some universal Scribe features that are described here:

[Key-Configuration-Concepts](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts)

But they also have some Entity only features that are described below:

## setTo (mixed, Optional)

Used in Entity Configs, setTo blocks are used to set a value of the field to what you specify in the config. For instance, let's say a user is making a request to create a resource that has a field which points to a userId. You could use a setTo block to force the resulting resource to point to a different userId than the one specified.

If placed in the settings block right below the mode key then setTo should be an array where the keys relate to the field names that will have their values set.

If placed in a settings block assigned to a field then a single value should be given for setTo -- this value is the value the field should be set too.

Here is an example of forcing the name of a resource to always be set to "foo" regardless of what the user requested -- this example would be the settings block just below the mode key in the config:

```
'settings'=>[
	'setTo'=>[
		'name'=>'foo',
	],
]
```

Here is an example of setTo used on a field:

```
'settings'=>[
	'setTo'=>'foo'
]
```



## enforce (mixed, Optional)

Enforce blocks are used to validate user input, to make sure what they entered matches with what you want them to have entered. It is a bit like setTo except instead of overriding what the user entered it throws an exception (which is preferred, because it doesn't lead to unexpected results the way that the setTo feature can).

Note that validation block can also be used for equivalent functionality in many circumstances. I recommend using "enforce" when you want to use a closure to validate a value, and the validation block the rest of the time.

If the enforce setting is applied to a field on an Entity that is an association, instead of a scalar value, an array should be used. This array will compare each key in the array to the values which are attempting to be set on the association.

When enforce is placed on setting block that is right below a mode key, then an array should also be used. This array will have each key in the array compared to the values being set to fields on the Entity in order to verify that they are correct.


Example -- name passed to a field must be foo:

```
'settings'=>[
	'enforce'=>'foo'
],
```


Example -- name passed to an association must be foo (for instance, if this settings block were placed on a association config, then the name passed to that association using chaining, must be foo):

```
'settings'=>[
	'enforce'=>[
		'name'=>'foo'
	]
],
```

Example -- name set on the Entity must be foo:

```
'settings'=>[
	'enforce'=>[
		'name'=>'foo'
	]
],
```

## validate (array, Optional)

Validation rules for the entity can be placed here. These rules are run before the Entity is persisted to the database.

By default, this functionality works just like Laravel validators (because it is default powered by it under the hood).

[validation](https://laravel.com/docs/5.5/validation)

Validation rules can only be placed in the settings block below the mode key. They, therefore, will need to be used when LifeCycleEvents are enabled on the Entity (see above).

Validation blocks have the following subkeys:

* **fields** -- (Optional, Linear Array|null) this is a list of fields on the Entity that will be validated. If omitted (which is recommended) the keys placed on the rules block will be internally copied to act as the fields list.
* **rules** -- (Associative Array) this is a list of field names as keys, with the Laravel validator options stored as the values of the array.
* **messages** -- (Optional, Associative Array) this is a list of custom validator messages, see the Laravel validation documentation in the "Customizing The Error Messages" section for more details. [customizing-the-error-messages](https://laravel.com/docs/5.6/validation#customizing-the-error-messages)
* **customAttributes** -- (Optional, Associative Array|null) this is a list of custom attributes, see the Laravel validation documentation in the "Specifying Custom Attributes In Language Files" section for more details.

A simple example might look like this:

```
'settings'=>[
	'validate'=>[
		'rules'=>[
			'name'=>'required|min:2',
		],
		'messages'=>NULL,
		'customAttributes'=>NULL,
	],
],
```

## toArray (array, Optional)

This block goes at the level just below the mode key. In this block you specify how the Entity will be converted to an array representation by Scribe default transformer (used when returning information about Entities that were modified by a request).

This lets you control exactly what data can come back automatically from your requests and how it's displayed.

Use these settings to make sure that information the front end needs to know about is returned from each PUT, POST and DELETE request, while also making sure no sensitive information is returned.

Every key in the block corresponds to a key that will be returned in the array. If the value is just an array, then a getter will be called on the on the Entity, for a field that matches the name of the key given (IE: a key of "name", would call "getName()"), the value returned will be the value displayed in the resulting array returned from the transformer.

You may set the following keys inside of a toArray block to further modify the toArray transformation behavior.

* **type** -- (Optional, may be: "get" | "literal" | null>, Defaults to "get") If "get" then the key is a property but we get it by calling get<Property name>. If 'literal' then a value key must be included, the value property may be a closure that returns a value or a static value. Use 'literal' to return custom data, that doesn't correspond directly to properties of the entity.
* **value** -- (Optional, mixed|null) The value to set the return to if it's 'literal', a closure or array expression closure may be used.
* **format** -- (Optional, string|null) Format used if this is a date time field. By default sql date format is used.
* **allowLazyLoad** (Optional, boolean|null, Defaults to false) If true then when a collection is encountered that isn't loaded, during the course of calling a get method, it will be lazy loaded from the db. Be careful because this can cause large amounts of load if used without caution.

A basic toArray block used to use getters for each field on an Entity might look like the following:

```
'toArray'=> [
	'id'=>[],
	'name'=>[],
	'releaseDate'=>[],
	'artist'=>[],
	'users'=>[],
]
```

## fields (array, Optional)

The fields block stores information related to specific fields. Standard Scribe config functionality applies here, but there are also 2 unique blocks that can be put in the fields block to control the permissions of the field.

### assign (array, Optional)

This block contains a list of keys, which relates to the types of assignments that can be made to this field. Assignment types correspond to methods that can be called on the entity (such as set<field name>, add<field name>, etc).

The value of each key is boolean as to whether or not the assign type is allowed.


* **set** -- (Optional, boolean|null, Defaults to permissive setting) set<fieldname> method allowed or not. 
* **add** -- (Optional, boolean|null, Defaults to permissive setting) add<fieldname> method allowed or not. 
* **remove** -- (Optional, boolean|null, Defaults to permissive setting) remove<fieldname> method allowed or not. Tested in: testChainRemove
* **setSingle** -- (Optional, boolean|null, Defaults to permissive setting) set<fieldname> method allowed or not. Works like set but changes pluralized field names to singular. For information on when you would use this vs "set" see the "addSingle" entry.
* **addSingle** -- (Optional, boolean|null, Defaults to permissive setting) add<fieldname> method allowed or not. Works like add but changes pluralized field names to singular. Generally, this is used if you have a field called something like: "users" but a method name to add a user called "addUser". 
* **removeSingle** -- (Optional, boolean|null, Defaults to permissive setting) remove<fieldname> method allowed or not. Works like remove but changes pluralized field names to singular. For information on when you would use this vs "set" see the "addSingle" entry.
* **null** -- (Optional, boolean|null, Defaults to the permissive setting) null assign types tell the system not to assign the entity that is manipulated. This is useful when an entity is already associated with another entity, but you want to interact with that entity any way without calling add or remove methods on the parent entity. Whether or not having no assign type is allowed.
* **setNull** -- (Optional, boolean|null, Defaults to permissive setting) This assign type sets a field to null.

Example -- a simple assign block might look like this:

```
'assign'=>[
	'add'=>true,
	'remove'=>true,
	'addSingle'=>true,
	'removeSingle'=>true,
],
```

### chain (array, Optional)

This block is assigned to associations in order to dictate what kind of chain type as allowed. A chain type refers to whether or not the request from the front end can create, read, update or delete entities accessed through this association as part of the same request.

Read more about chaining here: [key-features](https://github.com/tempestwf/tempest-tools-scribe/wiki#key-features)

The keys in the block related to the 4 chain types (create, read, update, delete) and a boolean value whether or not that chain type is allowed.

* **create** -- (Optional, boolean|null, Defaults to permissive setting)  Create type chaining allowed or not. 
* **update** -- (Optional, boolean|null, Defaults to permissive setting)  Update type chaining allowed or not. 
* **delete** -- (Optional, boolean|null, Defaults to permissive setting)  Delete type chaining allowed or not. 
* **read** -- (Optional, boolean|null, Defaults to permissive setting)  Read type chaining allowed or not. 

Example -- a simple chain block might look like this:

```
'chain'=>[
	'read'=>true
]
```

### options (array, Optional)

The options block is reserved for custom functionality -- it's up to the developer to find uses for this block as they see fit.

# All in one example

Here is a code block that shows an all in one example illustrating the options you can put into an Entity config. Note that the test cases used to set each piece of functionalty is also included (these can be found in the skeleton application).

```
// This is returned in the getTTConfig method of a entity.
$entityConfig = [
    '<string>'=>[ // Context keys may be layered as deep as you like. They are part of the contextual config nature of Scribe. See documentation for more details.
        '<"create" | "update" | "delete">'=>[ // Optional. Can be null to disable the block. Configs work the same for create, update and delete
            'extends'=>['<array|null>'], // Optional. An array of string paths to extend from else where in the array. The values from array at the paths specified will be used as defaults for for the config.
            'allowed'=>'<boolean|null>', // Defaults to true. Whether ot not this type of operation is permitted. Tested in: testAllowedWorks
            'permissive'=>'<boolean|null>', // Defaults to true. Whether or not to use "permissive" permissions. Permissive true means that we assume that everything is allowed unless specified other wise, and false works in the opposite manner.Tested in: testPermissiveWorks1
            'settings'=>[ // Optional. Can be null to disable the block. Settings related to the type of operation.
                'setTo'=>'<array|null>', // Optional. Array of field names with values to set them to, if a field name is an association then an array should be given which will be run on the entity that is associated. Runs on pre-persist. Tested In: testTopLevelSetToAndMutate
                'enforce'=>'<array|null>', // Optional. Array of field names with values to make sure they match, if a field name is an association then an array should be given which will be run on the entity that is associated. Runs on pre-persist. Tested in: testEnforceTopLevelWorks
                'closure'=>'<closure|null>', // Optional. A closure to test if the operation should go ahead. Tested in: testTopLevelClosure
                'mutate'=>'<closure|null>', // Optional. A closure to mutate the entity on pre-persist. Tested In: testTopLevelSetToAndMutate
                'validate'=>[ // Optional. Can be null to disable the block. Validation settings passed to a validator used on the class. Tested in: testValidatorWorks
                    'fields'=>[ // Optional. Can be null to disable the block.
                        '<string>'
                    ], // if not set the keys from rules will be used instead. By default this works like the fields passed to a Laravel validator.
                    'rules'=>[
                        '<string>'=>'<string|null>' // Validator rules. By default these are rules that are used by Laravel validator. The keys are the field names the rules apply to.
                    ], // Tested in: testValidatorWorks
                    'messages'=>[ // Optional. Can be null to disable the block.
                        '<string>'=>'<string|null>'
                    ], // Custom validator messages to return on failure. By default works with Laravel validator functionality.
                    'customAttributes'=>[ // Optional. Can be null to disable the block.
                        '<string>'=>'<string|null>'
                    ], // Custom attributes to pass to the validator. By default works with Laravel validator functionality.
                ],
            ],
            'toArray'=>[ // Optional. Can be null to disable the block. Settings that dictate how an entity is converted to array.
                '<string>'=>[ // Can be null to disable the block. Putting in an empty array will just assume get type. Key names that will be returned in the resulting array. If type is get this key must match a field/association name on the entity.
                    'type'=>'<"get" | "literal" | null>',// Defaults to "get". if "get" then the key is a property but we get it by calling get<Property name>. If 'literal' then a value key must be included, the value key may be a closure that returns a value or a static value.  Tested in: testToArrayBasicFunctionality
                    'value'=>'<mixed|null>', // Optional. The value to set the key to if it's a literal, a closure or array expression closure may be used.  Tested in: testToArrayBasicFunctionality
                    'format'=>'<string|null>', // Optional. Format used if this is a date time field. By default sql date format is used.  Tested in: testToArrayBasicFunctionality
                    'allowLazyLoad'=>'<boolean|null>', // Defaults to false. If true then when a collection is encountered that isn't loaded, during the course of calling a get method, it will be lazy loaded from the db. Be careful because this can cause huge amounts of load if used with out caution.  Tested in: testToArrayBasicFunctionality
                ]
            ],
            'fields'=>[ // Optional. Can be null to disable the block.
                '<string>'=>[ // Optional. Can be null to disable the block. Field name that the permissions here relate to.
                    'permissive'=>'<boolean|null>', // Defaults to true. Whether or not to use "permissive" permissions. Permissive true means that we assume that everything is allowed unless specified other wise, and false works in the opposite manner. Tested in: testPermissiveWorks1 / testPermissiveWorks2
                    'settings'=>[ // Optional. Can be null to disable the block.
                        'setTo'=>'<mixed|null>', // Optional. A value to set the field to. Tested in: testFastMode2AndLowLevelSetTo
                        'enforce'=>'<mixed|null>', // Optional. If on a field then we test to make sure the field value being set matches. If on an association then this value should be an array that compares the values to the properties being set on the association. Tested in: testLowLevelEnforce and testLowLevelEnforceOnRelation
                        'closure'=>'<closure|null>', // Optional. A closure that tests if the operation should be able to continue. Tested in testLowLevelClosure
                        'mutate'=>'<closure|null>', // Optional. A closure that mutates the values of the field before being committed to the DB. Tested in testLowLevelMutate
                    ],
                    'assign'=>[ // Optional. Types of assignment operations that are allowed or disallowed.
                        'set'=>'<boolean|null>', // Defaults to permissive setting. set<fieldname> method allowed or not. Tested in: testCreateAlbumAndArtistAndAddUserToAlbum
                        'add'=>'<boolean|null>', // Defaults to permissive setting. add<fieldname> method allowed or not. Tested in: testCreateAlbumAndArtistAndAddUserToAlbum
                        'remove'=>'<boolean|null>', // Defaults to permissive setting. remove<fieldname> method allowed or not. Tested in: testChainRemove
                        'setSingle'=>'<boolean|null>', // Defaults to permissive setting. set<fieldname> method allowed or not. Works like set but changes pluralized field names to singular.  Tested in: testCreateAlbumAndArtistAndAddUserToAlbum
                        'addSingle'=>'<boolean|null>', // Defaults to permissive setting. add<fieldname> method allowed or not. Works like add but changes pluralized field names to singular. Tested in: testCreateAlbumAndArtistAndAddUserToAlbum
                        'removeSingle'=>'<boolean|null>', // Defaults to permissive setting. remove<fieldname> method allowed or not. Works like remove but changes pluralized field names to singular. Tested in: testChainRemove
                        'null'=>'<boolean|null>', // Defaults to permissive setting. null assign types tell the system not to assign the entity that is manipulated. This is useful when an entity is already associated with another entity, but you want to interact with that entity any way with out calling add or remove methods on the parent entity. Tested in: testNullAssignType. Whether or not having no assign type is allowed.
                        'setNull'=>'<boolean|null>' // Defaults to permissive setting. This assign type sets a field to null.
                    ],
                    'chain'=>[ // Optional. Types of chaining that are allowed or not
                        'create'=>'<boolean|null>', // Defaults to permissive setting. Create type chaining allowed or not. Tested in: testCreateAlbumAndArtistAndAddUserToAlbum
                        'update'=>'<boolean|null>', // Defaults to permissive setting. Update type chaining allowed or not. Tested in: testUpdateWithChainAndEvents
                        'delete'=>'<boolean|null>', // Defaults to permissive setting. Delete type chaining allowed or not. Tested in: testMultiDeleteAndEvents
                        'read'=>'<boolean|null>' // Defaults to permissive setting. Read type chaining allowed or not. Tested in: testCreateAlbumAndArtistAndAddUserToAlbum
                    ]
                ]
            ],
            'options'=>[ // Optional. Can be null to disable the block.
                '<string>'=>'<mixed|null>', // Reserved for custom use cases
            ]
        ],
        'read'=>[
            'toArray'=>[ // Optional. Can be null to disable the block. Settings that dictate how an entity is converted to array.
                '<string>'=>[ // Can be null to disable the block. Putting in an empty array will just assume get type. Key names that will be returned in the resulting array. If type is get this key must match a field/association name on the entity.
                    'type'=>'<"get" | "literal" | null>',// Defaults to "get". if "get" then the key is a property but we get it by calling get<Property name>. If 'literal' then a value key must be included, the value key may be a closure that returns a value or a static value.  Tested in: testToArrayBasicFunctionality
                    'value'=>'<mixed|null>', // Optional. The value to set the key to if it's a literal, a closure or array expression closure may be used.  Tested in: testToArrayBasicFunctionality
                    'format'=>'<string|null>', // Optional. Format used if this is a date time field. By default sql date format is used.  Tested in: testToArrayBasicFunctionality
                    'allowLazyLoad'=>'<boolean|null>', // Defaults to false. If true then when a collection is encountered that isn't loaded, during the course of calling a get method, it will be lazy loaded from the db. Be careful because this can cause huge amounts of load if used with out caution.  Tested in: testToArrayBasicFunctionality
                ]
            ],
            'options'=>[ // Can be null to disable the block.
                '<string>'=>'<mixed|null>', // Reserved for custom use cases
            ]
        ]
    ]
];
```
