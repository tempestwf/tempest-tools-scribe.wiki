# Introduction

Scribe allows you to place Mutators (which are closures) and Closures (which refers to a closure used for validation/verification of data in your TTCongifs).

A Mutator (closure) is used to modify something before or after it's been initially processed. 

A Closure is used for validation/verification of data before it is processed.

To make a closure return an error just return "false" from the closure, or throw a custom exception, however you see fit. Otherwise, return true to allow code execution to continue.

The advantage of using Mutators and Closures over using standard Event Driven Design is that Mutators and Closures are context specific. That is to say that you can have the code implement different Mutators and Closures, and or enable and disable them depending on the context of the request.

For more information on what context is in Scribe see here:

[Key-Configuration-Concepts](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts)

The places that you can put Mutators and Closures are described elsewhere in the documentation:

[Setting-up-Your-Repositories](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-up-Your-Repositories)
[Setting-Up-Your-Entities](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-Up-Your-Entities)

This section of the guide will explain what values are passed to various Mutators and Closures.

# Repository Mutators and Closures

## Special notes:

Note that Mutators from Repos should return a key and a value. Returning an array with 2 items in it.
The key will replace keys that were stored in the scribe config, such as the name of a placeholder, or the column name associated with a group by.

For instance with a block like:

```
'groupBy'=>[
	'fields'=>[
		't.name'=>[
			'settings'=>[
				'mutate'=>function ($extra) {
					return [$extra['key'].'Mutated', 'not used'];
				},
			]
		]
	]
],
```

That is returned, will replace the 't.name' found in the config with t.nameMutated.

Also, note that repos have top-level mutator and closure blocks that go into the permission settings. These are perfect for doing processing that doesn't relate to a specific part of the config, but for the config, or the request from the front end as a whole.

The top-level mutator should return an array of 2 items, however only the second item is used. This item should contain the new filter query params, essentially replacing the front end's filter query that was passed. This lets you completely rewrite a filter query as you see fit.

## Data passed to Mutators and Closures in a Repo config

The argument passed to these closures will be an associative array with the following properties:

* *options* -- (Array) options that were set on the repo
* *optionOverrides* -- (Array) option overrides that were passed to the repo when the method that triggered the Mutator or Closure was called.
* *frontEndOptions* -- (Array) options passed from the front end.
* *qb* -- (QueryBuilderDqlWrapper) the wrapper that Scribe uses to access the Doctrine Query Builder.
* *queryHelper* -- (QueryBuilderHelper) the query builder helper used by the repo.
* *arrayHelper* -- (ArrayHelper) the array helper that has the shared information between the scribe components.
* *params* -- (Array) params that were passed from the front end (such as filters queries, etc).
* *key* -- (String) the key from the corresponding section of the Scribe config. This is discussed in more detail in the Special notes section above. Key will not be present in mutators or closures that relate to permissions applied to the config.
* *settings* -- (Array | String | null) these are the settings passed from the front end that are specifically relevant the mutator or closure currently in question. The same information can be found in the params element in the array that is passed to the mutator or closure, however, you don't have to dig for it if you look for it in settings. For instance, if a front-end query tries to pass in a placeholder's value, that value can be found in params['placeholders'][{placeholdername}]. However, if you are applying a mutator or a closure to a placeholder that corresponds with <placeholdername>, then the settings element will contain the same information can find in params['placeholders'][{placeholdername}]. This can also be a string, for instance, orderBys will pass a string into settings where the string is the direction of the order by that requested from the front end. groupBys will pass a null to settings because there are no additional settings for a group by. In a top-level mutator or closure, the settings should be the whole params from the filter query.
* *condition* -- (Array) conditions are only passed when the mutator or closure is applied to permissions in a config. It contains the condition that was passed to the front end filter query. For instance, if the permission is for the where clause, it may look like this: 
```
{"field":"t.name","type":"and","operator":"eq","arguments":["Where Test"]}
```
This corresponds to the filter parameters that were passed from the front end, that correspond to the filter for the t.name field. 

# Entities Mutators and Closures

## Special notes:

Top level mutators and closures will be passed an array with only 1 item in it. This item will be "self" as described below. Top level mutators and closures should only be used to make changes to the entity it's self, or do validation/verification on the entity as a whole.

When mutators are called that are assigned to a field, the mutator should return the new value that will be assigned to the field.

## Data passed to Mutators and Closures in an Entity config

The argument passed to these closures will contain:

* *self* -- (EntityContract) the entity it's self.
* *fieldName* -- (String) this is the name of the field that the mutator or closure was applied to.
* *value* -- (mixed) this is the value that is attempting to be set on the field.
* *configArrayHelper* -- (EntityArrayHelper) this is the config helper that is used by the entity.
