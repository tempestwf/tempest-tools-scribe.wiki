Scribe Repositories work like normal Repositories except they have convenience features managed by their config which enable automatically leveraging Scribe Entities, and building extendable queries based on the config.

Here are some of the features of Scribe Repositories:

#Extendable Queries

Very often in projects, I will find that I or developers I am working with are having to write very similar queries again and again stored in methods in entity repositories. Then when something changes related to the entities retrieved by the queries all those existing lines of code need to change to accommodate what’s new.

Scribe offers extendable queries, where queries can extend other queries depending on the configuration context. This is handled via the extended configuration nature of Tempest Tools. Now you never need to repeat yourself, and never need to change your query configurations in more than 1 place to keep up to date with the changes in your project.

# Filterable Index Actions

With most other solutions if you want to make your index actions filterable based on parameters passed from the front end you will have to write lots of custom code for each index. Additionally, the scope of what is returned by the index is hardcoded, and unless you want to create additional endpoints, and methods in your entity repositories you will be stuck with this limited functionality.

Along with its Extendable Query functionality Scribe has these problems covered. You may make additional routes to be able to specify what data is returned but you will not need to make additional controllers or methods in your repositories.

Out of the box, Scribe allows you to filter any endpoint by a filter passed from the front end. You can send it: where, having, order by and group by clauses as well as passing in placeholders that are used in your query.

With Scribes wide range of security, and configurability features you can use these filters with no risk that operations will take place that the user should not be able to complete (provided you configured the endpoint sufficiently for your own requirements).

This functionality allows any index to service any range of requests that the front end developer can imagine.

All data passed from the front end is processed as MySQL placeholders and uses additional vetting methods to prevent any sort of attack from taking place.

Other solutions that offer similar, but less feature rich functionality make you pass in the filter parameters in the body of the get request. This is not standards compliant and will break many popular edge systems your infrastructure may have in place. Scribe allows you to pass the filter as the body of the get request, a json encoded query passed as a get parameter, or as a sequence of get parameters (most standards compliant option).


# Making a Repository Scribe ready.

A Scribe Repository must extend "TempestTools\Scribe\Doctrine\RepositoryAbstract", or in the Skeleton application it can extend "App\Repositories\Repository".

Additionally, it must have a method to return a Scribe config for the Repository.

```
public function getTTConfig(): array
{
  return [];
}
```

As with all Scribe configs, the top level keys of the config will refer to contexts, and the second level of the config will refer to modes.

# Config modes

Repository modes in the config relating to the whether the Repository is being accessed to "create", "read", "update" or "delete".

The only mode that truly needs to be managed in the Repository config is "read". The other modes are mostly managed by the config for Entities.

## query block

The query block contains an array that describes a mysql query that will be executed through Doctrine. These query blocks are generally used for the base query for index action requests.

Since the query blocks are extendable and context-sensitive, you can use these blocks to build queries that extend one another to prevent any query logic ever needing to be repeated.

The following sections describe the way to build a query inside of the query block of a config for a context.

It should be noted that in all the sections of the query the keys are arbitrary names. The purpose and usefulness of these names is described here:

[descriptive-array-keys](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts#descriptive-array-keys)

An understanding of DQL is necessary for this section:

[query-builder](http://docs.doctrine-project.org/projects/doctrine-orm/en/latest/reference/query-builder.html)

[dql-doctrine-query-language](http://docs.doctrine-project.org/projects/doctrine-orm/en/latest/reference/dql-doctrine-query-language.html)

### select

A select block lets you define select parts of the query.

The values here are blocks that will be passed in as DQL (or SQL) to the Doctrine query being built.

Here is a simple example of the skeleton:

```
'select'=>[
	'artistsWithCustomAlias'=>'t',
	'innerJoinTest'=>'a',
],
```

### from

These sections set the "from" part of the query. You can include multiple "froms" if you like by setting an "append" value of "true". Each "from" is a different key value pair stored inside the "from" block.

If the "from" block is omitted, then a simple "from" block will be auto-generated with a table alias of "t"

Here are the different keys that go into a "from" block:

** *className* -- (string) Class name of the Entity associated with the base table from the query. 
** *alias* -- (string), // The alias to use in the "from". Tested in: testGeneralQueryBuilding. 
** *indexBy* -- (string|null, Optional). indexBy functionality of Doctrine. 
** *append* -- (boolean|null, Optional, Defaults to false) Whether or not to add as an additional "from", when you want more than 1 from in the query.

Here is a simple example

```
'from'=>[
	'fromTest'=>[
		'className'=>Artist::class,
		'alias'=>'t',
		'indexBy'=>null,
	]
],
```

### where / having

The where and having blocks use the same config syntax. They go in the where and having parts of the query respectively.

Condition blocks inside the where/having have a "type" and a "value"

** *type* -- ("and" | "or" | null>') If null then it's neither a 'and' or 'or' where clause, otherwise it can be set to 'and' or 'or' 
** *value* -- (string|array) Either a string used in the where clause or an array.  

The "value" key can have an array placed in it instead of simple DQL.

If an array of: ['expr'=>'<xpr name>', 'arguments'=>['<arguments, could be another xpr array>']] is used, then all parts will be parsed by the array helper, and corresponding xpr methods will be called with the specified arguments.

The array 

Example of where clause without "expr" array:

```
// Get Docrtine expression builder:
$expr = new Expr();
...
'where'=>[
	'simpleTest'=>[
		'type'=>'and',
		'value'=>$expr->eq(1, 1)
	]
]
```

Example using an "expr" array:

```
'where'=>[
	'exprArrayTest1'=>[
		'value'=>[
			'expr'=>'orX',
			'arguments'=>[
				[
					'expr'=>'eq',
					'arguments'=>[1,1]
				],
				[
					'expr'=>'neq',
					'arguments'=>[0,1]
				],
			]
		]
	]
]
```

Note that available expressions from the Doctrine expression build are:

```
['andX', 'orX', 'eq', 'neq', 'lt', 'lte', 'gt', 'gte', 'in', 'notIn', 'isNull', 'isNotNull', 'like', 'notLike', 'between' ]
```

### leftJoin / innerJoin

Blocks inside the leftJoin and innerJoin block form DQL blocks to control (you guessed it) leftJoins and innerJoins.

Each block for joins may have the following:

** *join* -- (string) A join part of the query, such as <table alias>.<relationship being joined to>. When using a queryType of sql use: <from alias>.<name of table to join too>. IE: t.Albums 
** *alias* -- (string) The alias the table will be joined as. Tested in: testGeneralQueryBuilding. Sql tested in testSqlQueryFunctionality
** *conditionType* -- ("ON" | "WITH" | null>) A condition type for the join such as: Expr\Join::WITH. 
** *condition* -- (string | null, Defaults to "ON") A condition to join on such as x = x.
** *indexBy* -- (string | null, Optional). Doctrine indexBy functionality. 

Example block

```
'innerJoin'=>[
	'innerJoinTest'=>[
		'join'=>'t.albums',
		'alias'=>'a',
		'conditionType'=>Expr\Join::WITH,
		'condition'=>$expr->eq(1, 1),
		'indexBy'=>null,
	]
],
```

### orderBy

The blocks in this block are used to build DQL orderBy statements for your query.

The keys in the orderBy blocks contain the following:

** *sort* -- (string|null) The field to be sorted by. 
** *order* -- ("ASC"|"DESC"|null) The direction to order by. ASC or DESC.

Example orderBy block

```
'orderBy'=>[
	'testOrderBy'=>[
		'sort'=>'t.id',
		'order'=>'DESC'
	]
],
```
### groupBy

GroupBys only have a scalar value for each entry in the block. This value is a field too groupBy.

Here is an example of a groupBy block:

```
'groupBy'=>[
	'groupByTest'=>'t.name'
],
```
Remeber that groupBy blocks generally should not be used unless you have agregate columns in your select.


 