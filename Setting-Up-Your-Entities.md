Scribe Entities work like normal Doctrine Entities but with additional functionality and convenience features built into them.

The additional Entity features are meant to be used with a Scribe extended Repository but can be used on their own as well.

The key difference when using Scribe is that your Entities will be automatically accessed by a Scribe Repository, calling the Entities methods to manipulate the Entity, as well as validating what data can be stored on the Entity, and etc.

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

This section will describe what to put in your config in order to control the behavior of the Entity.

## Modes
The top-level keys in the returned array are generally the Config Contexts. The next key down relates to the mode that the Entity is being accessed in.

There are 4 modes:

* **create** -- this means a new Entity is being created.
* **read** -- this means the Entity is being retrieved but is not being modified.
* **update** -- this means the Entity is being retrieved from the database and modified.
* **delete** -- this means the Entity is being retrieved from the database and deleted.

Using configuration Extendability the modes can inherit from each other. This is useful because very often you will want the functionality between the modes to match.

## Settings

The settings key can be applied in 2 places, at the level right below the mode, and or individually on each field.

In order for the settings that are applied at the level just below the mode to be able to run, you need to make you're able to use LifeCycleCallbacks.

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

## setTo

Used in Entity Configs, setTo blocks are used to set a value to what you specify in the config. For instance, let's say a user is making a request to create a resource that has a field which points to a userId. You could use a setTo block to force the resulting resource to point to a different userId than the one specified.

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



## enforce

Enforce blocks are used to validate user input, to make sure what they entered matches with what you want them to have entered. It is a bit like setTo except instead of overriding what the user entered it throws an exception (which is preferred, because it doesn't lead to unexpected results the way that the setTo feature can).

If the enforce setting is applied to a field on an Entity that is an association, instead of a scalar value, an array should be used. This array will compare each key in the array to the values which are attempting to be set on the association.

When enforce is placed on setting block that is right below a mode key, then an array should also be used. This array will have each key in the array compared to the values being set to fields on the Entity in order to verify that they are correct.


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

Example -- name set on the Entity must be foo:

```
'settings'=>[
	'enforce'=>[
		'name'=>'foo'
	]
],
```

## validate

Validation rules for the entity can be placed here. These rules be run before the Entity is persisted to the database.

By default, this functionality works just like Laravel validators (because it is default powered by it under the hood).

[validation](https://laravel.com/docs/5.5/validation)

Validation rules can only be placed in the settings block below the mode key. They, therefore, will need to be used when LifeCycleEvents are enabled on the Entity (see above).

Validation blocks have the following subkeys:

* **fields** -- (Optional, Linear Array|null) this is a list of fields on the Entity that will be validated. If omitted (which is recommended) the keys placed on the rules block will be internally copied to act as the fields list.
* **rules** -- (Associative Array) this is a list of field names as keys, with the Laravel validator options stored as the values of the array.
* **messages** -- (Optional, Associative Array) this is a list of custom validator messages, see the Laravel validation documentation in the "Customizing The Error Messages" section for more details.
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

## toArray

This block goes at the level just below the mode key. In this block you specify how the Entity will be converted to an array representation by Scribe default transformer (used when returning information about Entities that were modified by a request).

This lets you control exactly what data can come back automatically from your requests and how it's displayed.

Every key in the block corresponds to a key that will be returned in the array. If the value is just an array, then a getter will be called on the on the Entity, for a field that matches the name of the key given (IE: a key of name, would call getName()), the value returned will be the value displayed in the resulting array returned from the transformer.

You may set the following keys inside of a toArray block to further modify the toArray transformation behavior.

* **type** -- (Optional, may be: "get" | "literal" | null>, Defaults to "get") If "get" then the key is a property but we get it by calling get<Property name>. If 'literal' then a value key must be included, the value key may be a closure that returns a value or a static value.
* **value** -- (Optional, mixed|null) The value to set the key to if it's literal, a closure or array expression closure may be used.
* **format** -- (Optional, string|null) Format used if this is a date time field. By default sql date format is used.
* **allowLazyLoad** (Optional, boolean|null, Defaults to false) If true then when a collection is encountered that isn't loaded, during the course of calling a get method, it will be lazy loaded from the db. Be careful because this can cause huge amounts of load if used without caution.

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

## fields

The fields block stores information related to specific fields. Standard Scribe config functionality applies here, but there are also 2 unique blocks that can be put in the fields block to control the permissions of the field.

### assign

This block contains a list of keys, which relates to the types of assignments that can be made to this field. Assignment types correspond to methods that can be called on the entity (such as set<field name>, add<field name>, etc).

The value of each key is boolean as to whether or not the assign type is allowed.


* **set** -- (Optional, boolean|null, Defaults to permissive setting) set<fieldname> method allowed or not. 
* **add** -- (Optional, boolean|null, Defaults to permissive setting) add<fieldname> method allowed or not. 
* **remove** -- (Optional, boolean|null, Defaults to permissive setting) remove<fieldname> method allowed or not. Tested in: testChainRemove
* **setSingle** -- (Optional, boolean|null, Defaults to permissive setting) set<fieldname> method allowed or not. Works like set but changes pluralized field names to singular.
* **addSingle** -- (Optional, boolean|null, Defaults to permissive setting) add<fieldname> method allowed or not. Works like add but changes pluralized field names to singular. 
* **removeSingle** -- (Optional, boolean|null, Defaults to permissive setting) remove<fieldname> method allowed or not. Works like remove but changes pluralized field names to singular. 
* **null** -- (Optional, boolean|null, Defaults to the permissive setting) null assign types tell the system not to assign the entity that is manipulated. This is useful when an entity is already associated with another entity, but you want to interact with that entity any way without calling add or remove methods on the parent entity. Whether or not having no assign type is allowed.
* **setNull** -- (Optional, boolean|null, Defaults to permissive setting) This assign type sets a field to null.


