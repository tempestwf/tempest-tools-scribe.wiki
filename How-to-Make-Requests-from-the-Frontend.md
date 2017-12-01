# Introduction

Scribe route work like normal RESTful routes but with added features, and a standard way of transforming information.

Be aware that Scribe also has a powerful permissioning systems on the backend, so just because you request something, does not mean the backend developer has allowed you that access.

# Features of Frontend Requests

## Batching and Chaining
Other solutions for RESTful API’s out of the box will only let you Create, Update and Delete one resource at a time, and do not let you delve into making changes to associated resources in the same request.

This can be resource inefficient. Due to the overhead of having to make multiple requests, and the user experience can be impacted when multiple calls need to be made to the API in sequence to store all the needed information. This also requires developers to write custom code any time that more powerful endpoints beyond what is automatically supported is needed.

Furthermore you start to lose the simplicity and clarity that RESTful API’s provide when you need to create multiple end points for the same resource in order to support different types of requests from the front end.

Out of the box Scribe automatically supports Batching and Chaining, meaning that any number of entities may be created/updated/deleted with each request, and any associated entities (at any depth of association) may be created/updated/deleted as well.

With Scribes wide range of security, and configurability features you can use Batching and Chaining with no risk that operations will take place that the user should not be able to complete. Each entity that is modified, is modified exactly as if a separate RESTful request had been made to modify it with all the same security/validation features in place.

## Filterable Index Actions

With most other solutions if you want to make your index actions filterable based on parameters passed from the front end you will have to write lots of custom code for each index. Additionally, the scope of what is returned by the index is hardcoded, and unless you want to create additional endpoints, and methods in your entity repositories you will be stuck with this limited functionality.

Along with its Extendable Query functionality Scribe has these problems covered. You may make additional routes to be able to specify what data is returned but you will not need to make additional controllers or methods in your repositories.

Out of the box, Scribe allows you to filter any endpoint by a filter passed from the front end. You can send it: where, having, order by and group by clauses as well as passing in placeholders that are used in your query.

With Scribes wide range of security, and configurability features you can use these filters with no risk that operations will take place that the user should not be able to complete (provided you configured the endpoint sufficiently for your own requirements).

This functionality allows an index to service any range of requests that the front end developer can imagine.

All data passed from the front end is processed as MySQL placeholders and uses additional vetting methods to prevent any sort of attack from taking place.

Other solutions that offer similar, but less feature rich functionality make you pass in the filter parameters in the body of the get request. This is not standards compliant and will break many popular edge systems your infrastructure may have in place. Scribe allows you to pass the filter as the body of the get request, a json encoded query passed as a get parameter, or as a sequence of "get" parameters (most standards compliant option).

# GET Requests

Get Requests are filterable, allowing the frontend to filter/arrange the results by: where, having, orderBy, groupBy, and placeholders.

There are also options that can be passed to modify what is returned.

## Specifying how the Filters are Passed

Pass one of the following get params to let Scribe know where to look for your filter query:

queryLocation = {body | singleParam | params}

If "body" then the query was passed as a json in the body of the request

If "singleParam" it was passed in another get param called "query" as a json encoded string.

If "params" the query was passed as param syntax listed further down. By default 'params' is used, because it's the most standards complaint.

## Queries using Body or singleParam

When uses these types of filters, include a "query" key at the top of your JSON. Inside that query may be the following sub keys.

### where / having (array, Optional)

The where and having blocks work the same way, with one going to the where part of the query and the other going to the having part of the query.

Include in this block pass a linear array of filters. The values you may put in the filters are as follows:

* *field* -- (string) Field name with the alias of the table the field is on, such as t.id.
* *type* -- ("and"|"or") Is it a an 'and' or an 'or' criteria.
* *operator* -- (string) An expression name that will be used to generate the operator. If operator is 'andX' or 'orX' then 'conditions' value with a nested list of conditions is used instead of the 'arguments' value. By default the following operators are allowed: 'andX', 'orX', 'eq', 'neq', 'lt', 'lte', 'gt', 'gte', 'in', 'notIn', 'isNull', 'isNotNull', 'like', 'notLike', 'between'.
* *arguments* -- (mixed) Arguments to pass to the expression. If operator is 'andX' or 'orX' this is omitted. Conditions are used in instead. Generally just 1 argument is needed, for between operators use 2 arguments, and for in and notIn operators use a nested array of values -- 'arguments'=>[['<string>', '<string>']].
* *conditions* -- (array) Contains an array of additional criteria. This nested array has the exact same structure as the block above it in this example. If operator is not 'andX' or 'orX' this is omitted. This allows condition nesting.

Example:

```

"where": [{
	"field": "t.name",
	"type": "and",
	"operator": "eq",
	"arguments": ["BEETHOVEN"]
}],

```
### orderBy (array, Optional)

In this array pass keys that are the field name (including the table alias -- such as t.id) and the value is the direction of the order by (either: ASC or DESC).

Example:

```
"orderBy": {
	"t.name": "ASC",
	"t.id": "DESC"
},
```

### groupBy (array, Optional)

Each value in the array is a field name including the table alias -- such as t.id) to group by. Should only be used in queries that inherently have an aggregate in the select.

Example:

```
"groupBy": [
	"t.name",
	"t.id"
],
```

### placeholders (array, Optional)

The keys in this array are a placeholder name that is waiting to be used in the query.

The value is another array that contains the following:

* *value* -- (mixed) //Value to put in the placeholder.
* *type* -- (PDO::PARAM_* | \Doctrine\DBAL\Types\Type::* constant | null, Optional) type of the placeholders. 

Example:
```
"placeholders": {
	"test": {
		"value": 42,
	}
}
```

## Options using body or singleParam

The basic option settings you can pass from the frontend are as follows:

* *returnCount* -- (boolean|null, Defaults to true) Whether or not the count should be returned from and index action. 
* *limit* -- (int|null, Defaults to 100) The limit to apply to the query (max number of rows that will be returned).  
* *offset* -- (int|null, Default to 0) The offset for the query. If omitted index actions will return data starting at the first available row. 
* *useGetParams* -- (boolean|null, Defaults to true) Whether or not to expect the params to be in discrete get params format as illustrated below.  You would not pass this option directly from the frontend -- it will instead be detected from if you called the url like so: <url>?queryLocation=params, or if you omitted the queryLocation all together. 

There is also one additional option you can pass

Example:

```
"options": {
	"returnCount": true,
	"limit": 1,
	"offset": 1
}

```

### resourceIds (array, Optional)

In this array the key is the name of the resource id (as it would appear in the construction of the route in Laravel such as: users/{user}). The value is the placeholder name the key will be converted to. Placeholders created in this way will be added to the query as parameters for placeholders which the back end developer has put in the query to receive them.

This array is automatically populated or appended to by the controller based on parameters passed through the url. The ability for the frontend to specify resourceIds is included for use with custom logic.

## GET Example of what is Possible with Body or singleParam

```
// This would be passed in a get request to an end point as json encoded string if either: <url>?queryLocation=body or <url>?queryLocation=singleParam&query=<json>
$frontEndQueryToGet = [
    'query'=>[
        'where'=>[ // Optional block. In this block filters can be set that will be applied to the where clause of the query. Tested in: testGeneralQueryBuilding
            [
                'field'=>'<string>', //Field name with the alias of the table the field is on, such as t.id. Tested in: testGeneralQueryBuilding
                'type'=>'<"and"|"or">', // Is it a an 'and' or an 'or' criteria. Tested in: testGeneralQueryBuilding
                'operator'=>'<string>', // An expression name that will be used to generate the operator. If operator is 'andX' or 'orX' then 'conditions' value with a nested list of conditions is used instead of the 'arguments' value. By default the following operators are allowed: 'andX', 'orX', 'eq', 'neq', 'lt', 'lte', 'gt', 'gte', 'in', 'notIn', 'isNull', 'isNotNull', 'like', 'notLike', 'between'. Tested in: testGeneralQueryBuilding
                'arguments'=>['<mixed>'],  // Arguments to pass to the expression. If operator is 'andX' or 'orX' this is omitted. Conditions are used in instead. Generally just 1 argument is needed, for between operators use 2 arguments, and for in and notIn operators use a nested array of values -- 'arguments'=>[['<string>', '<string>']]. //Tested in: testGeneralQueryBuilding
                'conditions'=>['<array>'] // Contains an array of additional criteria. This nested array has the exact same structure as the block above it in this example. If operator is not 'andX' or 'orX' this is omitted. This allows condition nesting. //Tested in: testGeneralQueryBuilding
            ]
        ],
        'having'=>[ // Optional block. Works the same as the where block but applied to criteria to the having clause of the query. Tested in: testGeneralQueryBuilding
            [
                'field'=>'<string>', //Field name with the alias of the table the field is on, such as t.id. Tested in: testGeneralQueryBuilding
                'type'=>'<"and"|"or">', // Is it a an 'and' or an 'or' criteria. Tested in: testGeneralQueryBuilding
                'operator'=>'<string>', // An expression name that will be used to generate the operator. If operator is 'andX' or 'orX' then 'conditions' value with a nested list of conditions is used instead of the 'arguments' value. By default the following operators are allowed: 'andX', 'orX', 'eq', 'neq', 'lt', 'lte', 'gt', 'gte', 'in', 'notIn', 'isNull', 'isNotNull', 'like', 'notLike', 'between'. Tested in: testGeneralQueryBuilding
                'arguments'=>['<mixed>'],  // Arguments to pass to the expression. If operator is 'andX' or 'orX' this is omitted. Conditions are used in instead. Generally just 1 argument is needed, for between operators use 2 arguments, and for in and notIn operators use a nested array of values -- 'arguments'=>[['<string>', '<string>']]. //Tested in: testGeneralQueryBuilding
                'conditions'=>['<array>'] // Contains an array of additional criteria. This nested array has the exact same structure as the block above it in this example. If operator is not 'andX' or 'orX' this is omitted. This allows condition nesting. //Tested in: testGeneralQueryBuilding
            ]
        ],
        'orderBy'=>[ // Optional block. This block will add criteria to the order by clause of the query. Tested in: testGeneralQueryBuilding
            '<string>'=>'<"ASC" | "DESC">' // The key is the field name (including the table alias -- such as t.id) and the value is the direction of the order by. Tested in: testGeneralQueryBuilding
        ],
        'groupBy'=>[ // Optional block. Tested in: testGeneralQueryBuilding
            '<string>' // Each value is the a field name including the table alias -- such as t.id) to group by. Should only be used in queries that inherently have an aggregate in the select. Tested in: testGeneralQueryBuilding
        ],
        'placeholders'=>[ // Optional block. This blocks lets the frontend pass in values for placeholders which the back end developer has added to the base query. Tested in: testGeneralQueryBuilding
            '<string>'=>[ // The key is a placeholder name that is waiting to be used in the query. Tested in: testGeneralQueryBuilding
                'value'=>'<mixed>', //Value to put in the placeholder. Tested in: testGeneralQueryBuilding
                'type'=>'<PDO::PARAM_* | \Doctrine\DBAL\Types\Type::* constant | null>' // Optional type of the placeholders. Tested in: testGeneralQueryBuilding
            ]
        ],
    ],
    'options'=>[ // Optional block. This block lets you pass in options related to the query. You may add your own keys and values for your own implementations as well. These options will be passed to the repository actions that are called and may be referenced by your custom event listeners and closures.
        'returnCount'=>'<boolean|null>', // Defaults to true. Whether or not the count should be returned from and index action. Tested in: testGeneralDataRetrieval
        'limit'=>'<int|null>', // Defaults to 100. The limit to apply to the query (max number of rows that will be returned).  Tested in: testGeneralQueryBuilding
        'offset'=>'<int|null>', // Default to 0. The offset for the query. If omitted index actions will return data starting at the first available row. Tested in: testGeneralQueryBuilding
        'useGetParams'=>'<boolean|null>',// Defaults to true. Whether or not to expect the params to be in discrete get params format as illustrated below.  You would not pass this option directly from the frontend -- it will instead be detected from if you called the url like so: <url>?queryLocation=params, or if you omitted the queryLocation all together.  Tested in testGeneralQueryBuildingWithGetParams
        'resourceIds'=>[ // Optional block.
            '<string>'=>'<string>' // The key is the name of the resource id (as it would appear in the construction of the route in Laravel such as: users/{user}). The value is the placeholder name the key will be converted to. Placeholders created in this way will be added to the query as parameters for placeholders which the back end developer has put in the query to receive them.
        ] // This is automatically populated or appended to by the controller based on parameters passed through the url. The ability for the frontend to specify resourceIds is included for use with custom logic.
    ]
];
```

## GET Example JSON with body or singleParam

```
{
	"query": {
		"where": [{
			"field": "t.name",
			"type": "and",
			"operator": "eq",
			"arguments": ["BEETHOVEN"]
		}],
		"having": [{
			"field": "t.name",
			"type": "and",
			"operator": "eq",
			"arguments": ["BEETHOVEN"]
		}],
		"orderBy": {
			"t.name": "ASC",
			"t.id": "DESC"
		},
		"groupBy": [
			"t.name",
			"t.id"
		],
		"placeholders": {
			"test": {
				"value": 42,
			}
		}
	},
	"options": {
		"returnCount": true,
		"limit": 1,
		"offset": 1
	}
}
```

## GET filtering using params (Default Method)

All the same, functionality detailed above when using Body or SingleParam style filters is also available for passing in discrete get params to filter the results of a request.

The following details how to pass your filter and options from the frontend as discrete params instead of as a json encoded string.

Example:

```
<url>?queryLocation=params&and_where_eq_a-name=Brahms
```

Get param query syntax:

## where / having

Where or having: 

```
<and|or>_<where|having>_<string>_<string>_<?int>=<mixed>
```

The optional number at the end is so you can have conditions that are are identical in key name, but have different values.

The first string is the operator name, and the second string is the "field name".

If the where operator is "in" or "between" then use an array for the addition arguments: IE:

```
<and|or>_<where|having>_<string>_<string>_<?int>[]=value1
<and|or>_<where|having>_<string>_<string>_<?int>[]=value2
```

Example: 
```
and_where_eq_t-name=bob
and_where_eq_t-name_2=rob
```
Example: 
```
and_where_in_t-name[]=bob
and_where_in_t-name[]=rob
```

The above example would search for the name either "bob" or "rob".

Example: 
```
and_where_between_t-id[]=1
and_where_between_t-id[]=2
```

The above example would search for a range between 1 and 2.

Note: In field names always replace the dot (such as t.name) with a dash.

When using an andX or orX operator. Json encode the value using standard syntax described above

Example: 
```
and_where_andX=[[{"field":"t.name","operator":"eq","arguments":["BEETHOVEN"]},{"field":"t.name","operator":"neq","arguments":["BACH"]}]]
```

## orderBy

orderBy: 
```
orderBy_<string>=<ASC|DESC>
```
The first string is the field name with the table alias (such as t-id), the value is the direction to order by.

Example: 
```
orderBy_t-name=ASC
```

## groupBy

groupBy: 
```
groupBy[]=<string>
``` 

The strings are the field names with the table alias (such as t-id).

Example: 
```
groupBy[]=t-name
```

## placeholder

placeholder: 
```
placeholder_<string>_<?string>=<mixed>
```
The first string is the placeholder name. The second string is an optional placeholder type.

Example: 
```
placeholder_myPlaceholder1=1
placeholder_myPlaceholder2_integer=2
```

## option
option: 
```
option_<string>=<mixed>
```

The string is an option name, the value is whatever you would like to set that option too.

Example: 
```
option_returnCount=1
option_limit=1
option_offset=1
```
# Non GET Requests

Feature Batching and Chaining and a standardized way of dealing with whole object graphs of resources from the frontend.

Here are some important notes:

* *POST* -- with POST requests you may either pass a linear array containing sub arrays full of params (for a batch of resources, one in each sub-array), or you may pass just key-value pairs of params to create just one resource.
* *PUT* -- with a PUT request you may pass a resource id to the URL (such as /users/{user}) to update a single resource, or you may pass an array of params and use a URL where the resource id is batch (such as /users/batch) to update multiple resources with one request.
* *DELETE* -- DELETE requests work the same way as PUT requests (described above).

Non GET Requests can use either simplifiedParams or not. simplifiedParams are not quite as efficiently processed on the backend, but they are simpler to work with. simplifiedParams analyze the data you pass from the front end to convert to standard params on the back end.

All Non Get Requests have up to 2 blocks in the request.

## params (array)

This holds the params that will be converted to values stored on resources on the back end.

More details are below.

## options (array, Optional)

This contains options for the request.

Here are the options that may be passed (note you also can pass your own custom options for custom code to detect):

### simplifiedParams (boolean, Default to false)

May also be set as a different default on the controller. This value is whether or not to process the params as standard verbose params or simplified params. Both param examples are below.

### testMode (boolean, Defaults to false)

If set to true then data will be rolled back instead of committed. This lets you write test cases that use the API but not store anything in the db.

### toArray (array, Optional)

* *completeness* -- ("full" | "limited" | "minimal" | "none" | null, Defaults to "full") if "full" then all data will be shown so long as it wouldn't trigger an infinite loop (relations between entities are omitted as soon as they loop back on them selves), if "limited" then all data will be shown but relations leading to already processed entities will not be shown, if "minimal" the same entity will never be shown twice in the return and an empty array will be in its place, if "none" nothing is returned.
* *maxDepth* -- (int|null, Optional) How deep should the to array go. You can use this option to prevent unnecessary levels of depth in your return. Tested in: testToArrayBasicFunctionality
* *excludeKeys'* -- (string, Optional) Each string is the name of a field or association that should be returned in the resulting array from the back end. Use this to prevent certain keys from being converted to array to trim the return. 
* *allowOnlyRequestedParams* -- (boolean|null, Defaults to true) If true only the params that you requested to be changed on the affected entities will be shown on the return. This filters out any fields or associations that you did not request to be changed directly with this request. 
* *forceIncludeKeys* -- (string, Defaults to: ['id']) These are keys to include in the result even if you didn't request to change them. 


