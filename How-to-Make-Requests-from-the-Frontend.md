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

## Queries using Body and singleParam

When uses these types of filters, include a "query" key at the top of your JSON. Inside that query may be the following sub keys.

### where / having (array, Optional)

The where and having blocks work the same way, with one going to the where part of the query and the other going to the having part of the query.

Include in this block pass a linear array of filters. The values you may put in the filters are as follows:

* *field* -- (string) Field name with the alias of the table the field is on, such as t.id.
* *type* -- ("and"|"or") Is it a an 'and' or an 'or' criteria.
* *operator* -- (string) An expression name that will be used to generate the operator. If operator is 'andX' or 'orX' then 'conditions' value with a nested list of conditions is used instead of the 'arguments' value. By default the following operators are allowed: 'andX', 'orX', 'eq', 'neq', 'lt', 'lte', 'gt', 'gte', 'in', 'notIn', 'isNull', 'isNotNull', 'like', 'notLike', 'between'.
* *arguments* -- (mixed) Arguments to pass to the expression. If operator is 'andX' or 'orX' this is omitted. Conditions are used in instead. Generally just 1 argument is needed, for between operators use 2 arguments, and for in and notIn operators use a nested array of values -- 'arguments'=>[['<string>', '<string>']].
* *conditions* -- (array) Contains an array of additional criteria. This nested array has the exact same structure as the block above it in this example. If operator is not 'andX' or 'orX' this is omitted. This allows condition nesting.

### orderBy (array, Optional)

In this array pass keys that are the field name (including the table alias -- such as t.id) and the value is the direction of the order by.

### groupBy (array, Optional)

Each value in the array is a field name including the table alias -- such as t.id) to group by. Should only be used in queries that inherently have an aggregate in the select.

### placeholders (array, Optional)

The keys in this array are a placeholder name that is waiting to be used in the query.

The value is another array that contains the following:

* *value* -- (mixed) //Value to put in the placeholder.
* *type* -- (PDO::PARAM_* | \Doctrine\DBAL\Types\Type::* constant | null, Optional) type of the placeholders. 
