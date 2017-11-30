# Making Your Routes Scribe Ready

The Skeleton Application uses Dingo, so all examples given will be with Dingo.

[dingo](https://github.com/dingo/api)

Tempest Tool's routes generally use the Tempest Tools Extractor Middleware:

[Laravel-Request-Extractor-Documentation](https://github.com/tempestwf/tempest-tools-common/wiki/Laravel-Request-Extractor-Documentation)

They also tend to use Moat (A Tempest Tools ACL related Middleware):

[tempest-tools-moat](https://github.com/tempestwf/tempest-tools-moat)

In order to use Scribe functionality on your routes, you will need to use the PrimeController Middleware.

You must add the Middleware to your Kernel.php in order to use it:

\app\Http\Kernel.php

```
/**
 * The application's route middleware.
 *
 * These middleware may be assigned to groups or used individually.
 *
 * @var array
 */
protected $routeMiddleware = [
	'auth.basic' => AuthenticateWithBasicAuth::class,
	'throttle'   => ThrottleRequests::class,
	'acl' => AclMiddleware::class,
	'basic.extractor' => BasicDataExtractorMiddleware::class,
	'prime.controller' => PrimeControllerMiddleware::class
];
```
# Configuring You Route

There are 3 properties you can set you on your Route.

## ttPath (array, Defaults to ['default'])

This is the preferred context path for the route. Setting this here will cascade down into the Controller, Repository, and Entities setting the Context path for all of them for when this route is called.

See here for more details.

[Contextual,-Extendable-Configurations-and-More](https://github.com/tempestwf/tempest-tools-scribe/wiki/Contextual,-Extendable-Configurations-and-More)

[Key-Configuration-Concepts](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts)

## ttFallback (array, Defaults to ['default'])

This is the fallback context path for the route. Setting this here will cascade down into the Controller, Repository, and Entities setting the Context path for all of them for when this route is called.

## configOverrides (array, Optional)

This is an array of overrides for the Controller configuration. With this array, you can override options set in your controller config, on a route by route basis as you see fit.

Note that your overrides need not take context or mode into account -- they are copied over the final Controller config after context and mode are taken into account.

For more information on Controller configs, see here:

[Setting-up-Your-Controllers](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-up-Your-Controllers)

# Naming your route

Scribe Routes are recommended, but not required to include the "context" in the URL.

The examples that are given here take this into account.

# Examples

Here are some examples taken from the Skeleton application

```
// Scribe routes:

$api->version(
    'V1',
    [
        'middleware' => ['basic.extractor', 'prime.controller', 'acl'],
        'provider'   => 'V1',
        'permissions' => [],
        'ttPath'=>['guest'],
        'ttFallback'=>['default'],
        'configOverrides'=>[],
    ],
    function () use ($api)
    {
        $api->get('/contexts', ContextController::class . '@index');
        $api->get('/contexts/{context}', ContextController::class . '@show');
        $api->get('/contexts/guest/albums', AlbumController::class . '@index');
        $api->get('/contexts/guest/artists', ArtistController::class . '@index');
        $api->get('/contexts/guest/albums/{id}', AlbumController::class . '@show');
        $api->get('/contexts/guest/artists/{id}', ArtistController::class . '@show');
    }
);


$api->version(
    'V1',
    [
        'middleware' => ['basic.extractor', 'prime.controller', 'acl'],
        'provider'   => 'V1',
        'permissions' => [ArrayExpressionBuilder::template(PermissionsTemplatesConstants::URI)],
        'ttPath'=>['user'],
        'ttFallback'=>['default'],
        'configOverrides'=>[],
    ],
    function () use ($api)
    {
        $api->resources([
            '/contexts/user/albums'=> AlbumController::class,
            '/contexts/user/artists'=>ArtistController::class,
            '/contexts/user/users'=> UserController::class
        ]);
    }
);

$api->version(
    'V1',
    [
        'middleware' => ['basic.extractor', 'prime.controller', 'acl'],
        'provider'   => 'V1',
        // For reasons I can not figure out dingo with laravel doesn't always put a slash at the front of a uri internally. It's unreliable so I made this template to compensate
        'permissions' => [ArrayExpressionBuilder::template(PermissionsTemplatesConstants::URI_FORCE_FIRST_SLASH)],
        'ttPath'=>['user/users'],
        'ttFallback'=>['default'],
        'configOverrides'=>[],
    ],
    function () use ($api)
    {
        $api->get('/contexts/user/users/{user}/albums', AlbumController::class . '@index');
    }
);

$api->version(
    'V1',
    [
        'middleware' => ['basic.extractor', 'prime.controller', 'acl'],
        'provider'   => 'V1',
        'permissions' => [ArrayExpressionBuilder::template(PermissionsTemplatesConstants::URI_FORCE_FIRST_SLASH)],
        'ttPath'=>['admin/users'],
        'ttFallback'=>['default'],
        'configOverrides'=>[],
    ],
    function () use ($api)
    {
        $api->get('/contexts/admin/users/{user}/albums', AlbumController::class . '@index');
    }
);

$api->version(
    'V1',
    [
        'middleware' => ['basic.extractor', 'prime.controller', 'acl'],
        'provider'   => 'V1',
        'permissions' => [],
        'ttPath'=>['guest/artists'],
        'ttFallback'=>['default'],
        'configOverrides'=>[],
    ],
    function () use ($api)
    {
        $api->get('/contexts/guest/artists/{artist}/albums', AlbumController::class . '@index');
    }
);

$api->version(
    'V1',
    [
        'middleware' => ['basic.extractor', 'prime.controller', 'acl'],
        'provider'   => 'V1',
        'permissions' => [ArrayExpressionBuilder::template(PermissionsTemplatesConstants::URI)],
        'ttPath'=>['admin'],
        'ttFallback'=>['default'],
        'configOverrides'=>[],
    ],
    function () use ($api)
    {
        $api->resources([
            '/contexts/admin/albums'=>AlbumController::class,
            '/contexts/admin/artists'=>ArtistController::class,
            '/contexts/admin/users'=>UserController::class,
        ]);
    }
);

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