# Introduction

This section includes an example User resource. I selected a User resource because it is the most complex resource currently present in the Skeleton application. Most resources will be much simpler than this example, but by seeing a somewhat complex example you should be able to get a feel for how to build more complex Scribe resources. The user resource can have Roles and Permissions, it also can have Albums assigned to it. It also is the Entity that represents the current logged in user.



## User Entity

```
<?php

namespace App\API\V1\Entities;

use App\Entities\Traits\Deletable;
use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;
use Doctrine\ORM\Mapping AS ORM;
use TempestTools\Moat\Contracts\HasRolesContract;
use TempestTools\Moat\Contracts\HasIdContract;
use TempestTools\Moat\Entity\HasPermissionsOptimizedTrait;
use TempestTools\Common\Constants\CommonArrayObjectKeyConstants;
use TempestTools\Common\Contracts\ExtractableContract;
use TempestTools\Common\Utility\ExtractorOptionsTrait;
use Illuminate\Contracts\Auth\Authenticatable as AuthenticatableContract;
use App\Entities\Traits\Authenticatable;
use TempestTools\Scribe\Laravel\Doctrine\EntityAbstract;
use TempestTools\Moat\Contracts\HasPermissionsContract;

/** @noinspection LongInheritanceChainInspection */

/**
 * @ORM\Entity(repositoryClass="App\API\V1\Repositories\UserRepository")
 * @ORM\Table(name="users")
 * @ORM\HasLifecycleCallbacks
 */
class User extends EntityAbstract implements HasRolesContract, HasPermissionsContract, HasIdContract, ExtractableContract, AuthenticatableContract
{
    use Authenticatable, HasPermissionsOptimizedTrait, Deletable, ExtractorOptionsTrait;
	
	/**
	 * @ORM\Column(type="string", nullable=true, name="name")
	 * @var string $name
	 */
	protected $name;

    /**
     * @ORM\Column(type="string", nullable=true, name="address")
     * @var string $name
     */
    protected $address;

	/**
	 * @ORM\Column(type="string", nullable=true, name="job")
	 * @var string $job
	 */
	protected $job;

	/**
     * ArrayCollection|App\API\V1\Entities\Album[]
	 * @ORM\ManyToMany(targetEntity="App\API\V1\Entities\Album", inversedBy="users", fetch="EXTRA_LAZY")
	 * @ORM\JoinTable(
	 *     name="AlbumToUser",
	 *     joinColumns={@ORM\JoinColumn(name="user_id", referencedColumnName="id", nullable=false, onDelete="CASCADE")},
	 *     inverseJoinColumns={@ORM\JoinColumn(name="album_id", referencedColumnName="id", nullable=false, onDelete="CASCADE")}
	 * )
	 */
	protected $albums;

	/**
	 * @ORM\ManyToMany(targetEntity="App\API\V1\Entities\Permission", mappedBy="users", cascade={"persist"}, fetch="EXTRA_LAZY")
	 */
	private $permissions;

	/**
	 * @ORM\ManyToMany(targetEntity="App\API\V1\Entities\Role", mappedBy="users", cascade={"persist"}, fetch="EXTRA_LAZY")
	 */
	private $roles;


    /**
     * @ORM\Id
     * @ORM\GeneratedValue(strategy="AUTO")
     * @ORM\Column(type="integer", name="id")
     * @var int $id
     */
    public $id;

    /**
     * User constructor.
     */
    public function __construct()
    {
        $this->albums = new ArrayCollection();
        $this->roles = new ArrayCollection();
        $this->permissions = new ArrayCollection();
        parent::__construct();
    }

    /**
     * @return int
     */
    public function getId():?int
    {
        return $this->id;
    }

    /**
     * @param int $id
     *
     * @return User
     */
    public function setId($id):User
    {
        $this->id = $id;

        return $this;
    }

    /**
     * Used by BasicDataExtractorMiddleware to retrieve the information about the currently logged in user.
     * @return array
     */
    public function extractValues() : array
    {
        return [
            CommonArrayObjectKeyConstants::USER_KEY_NAME => [
                'id'=>$this->getId(),
                'name'=>$this->getName(),
                'job'=>$this->getJob(),
                'password'=>$this->getPassword(),
                'email'=>$this->getEmail(),
                'timeDeleted'=>$this->getTimeDeleted()
            ]
        ];
    }
	
	/**
	 * @return string
	 */
	public function getName():?String
	{
		return $this->name;
	}
	
	/**
	 * @param string $name
	 *
	 * @return User
	 */
	public function setName(string $name):User
	{
		$this->name = $name;
		
		return $this;
	}
	
	/**
	 * @return string
	 */
	public function getJob():?String
	{
		return $this->job;
	}
	
	/**
	 * @param string $job
	 *
	 * @return User
	 */
	public function setJob(string $job):User
	{
		$this->job = $job;
		
		return $this;
	}

    /**
     * @return Collection|NULL
     */
    public function getRoles():?Collection
    {
        return $this->roles;
    }

    /**
     * @return Collection|NULL
     */
    public function getPermissions():?Collection
    {
        return $this->permissions;
    }


    /**
     * @param string $address
     * @return User
     */
    public function setAddress(string $address): User
    {
        $this->address = $address;
        return $this;
    }

    /**
     * @return string
     */
    public function getAddress(): ?string
    {
        return $this->address;
    }

    /**
     * @return Collection|NULL
     */
    public function getAlbums(): ?Collection
    {
        return $this->albums;
    }

    /**
     * @param Album $album
     * @param bool $preventLoop
     * @return User
     */
    public function addAlbum(Album $album, bool $preventLoop = false): User
    {
        if ($preventLoop === false) {
            $album->addUser($this, true);
        }

        $this->albums[] = $album;
        return $this;
    }

    /**
     * @param Album $album
     * @param bool $preventLoop
     * @return User
     */
    public function removeAlbum(Album $album, bool $preventLoop = false): User
    {
        if ($preventLoop === false) {
            $album->removeUser($this, true);
        }

        $this->albums->removeElement($album);
        return $this;
    }

    /**
     * @param Role $role
     * @param bool $preventLoop
     * @return User
     */
    public function addRole(Role $role, bool $preventLoop = false): User
    {
        if ($preventLoop === false) {
            $role->addUser($this, true);
        }

        $this->roles[] = $role;
        return $this;
    }

    /**
     * @param Role $role
     * @param bool $preventLoop
     * @return User
     */
    public function removeRole(Role $role, bool $preventLoop = false): User
    {
        if ($preventLoop === false) {
            $role->removeUser($this, true);
        }
        $this->roles->removeElement($role);
        return $this;
    }


    /**
     * @param Permission $permission
     * @param bool $preventLoop
     * @return User
     */
    public function addPermission(Permission $permission, bool $preventLoop = false): User
    {
        if ($preventLoop === false) {
            $permission->addUser($this, true);
        }

        $this->permissions[] = $permission;
        return $this;
    }

    /**
     * @param Permission $permission
     * @param bool $preventLoop
     * @return User
     */
    public function removePermission(Permission $permission, bool $preventLoop = false): User
    {
        if ($preventLoop === false) {
            $permission->removeUser($this, true);
        }
        $this->permissions->removeElement($permission);
        return $this;
    }


    /**
     * @return array
     * @throws \RuntimeException
     */
    public function getTTConfig(): array
    {
        /** @noinspection NullPointerExceptionInspection */
        return [
            // Default context is the one that we fall back too, and other context inherit from.
            'default'=>[
                'create'=>[
                    'allowed'=>false,
                    'settings'=>[
                        'validate'=>[ // Validates name and email and inherited by the rest of the config
                            'rules'=>[
                                'name'=>'required|min:2',
                                'email'=>'required|email',
                                'password'=>'required|min:8'
                            ],
                            'messages'=>NULL,
                            'customAttributes'=>NULL,
                        ],
                    ],
                    // When converted to an array, the following fields can be returned
                    'toArray'=> [
                        'id'=>[],
                        'name'=>[],
                        'email'=>[],
                        'address'=>[],
                        'job'=>[],
                        'albums'=>[],
                        'permissions'=>[],
                        'roles'=>[],
                    ]
                ],
                'update'=>[
                    'extends'=>[':default:create'],
                    'settings'=>[
                        'validate'=>[ // The fields here are not required when doing an update, so change them to not required.
                            'rules'=>[
                                'name'=>'min:2',
                                'email'=>'email',
                                'password'=>'min:8'
                            ],
                        ],
                    ],
                ],
                'delete'=>[
                    'extends'=>[':default:update'],
                ],
                'read'=>[ // Same as default create
                    'extends'=>[':default:update']
                ],
            ],
            // Configuration for when in user context. Extends default.
            'user'=>[
                'create'=>[
                    'extends'=>[':default:create'],
                    'allowed'=>false,
                    'permissive'=>false,
                    'settings'=>[
                        // If you are in user context, then you should only be able to alter your self. We enforce that the userId match with currently logged in user.
                        'enforce'=>[
                            'id'=>$this->getArrayHelper()->parseArrayPath([CommonArrayObjectKeyConstants::USER_KEY_NAME, 'id'])
                        ],
                    ],
                    'fields'=>[ // Users should only be able to add remove albums from them selves with no chaining to create, update or delete
                        'albums'=>[
                            'permissive'=>false,
                            'assign'=>[
                                'add'=>true,
                                'remove'=>true,
                                'addSingle'=>true,
                                'removeSingle'=>true,
                            ],
                            'chain'=>[
                                'read'=>true
                            ]
                        ],
                        'name'=>[ // Users can update their name
                            'permissive'=>true,
                        ],
                        'job'=>[ // Users can update their job
                            'permissive'=>true,
                        ],
                        'address'=>[ // Users can update their address
                            'permissive'=>true,
                        ],
                        'email'=>[ // Users can update their address
                            'permissive'=>true,
                        ],
                        'password'=>[ // Users can update their address
                            'permissive'=>true,
                        ]
                    ],
                ],
                'update'=>[
                    'extends'=>[':user:create'], // inherits all of user create, but turns on the allowed flag so now a user can update them selves
                    'allowed'=>true
                ],
                'delete'=>[
                    'extends'=>[':user:create'], // users can not delete them selves
                    'allowed'=>false
                ],
                'read'=>[ // Same as default create
                    'extends'=>[':default:create']
                ],
            ],
            'admin'=>[ // admins can do the same thing as users except to any user, and they do not have update and delete restricted
                'create'=>[
                    'extends'=>[':user:create'],
                    // We override the enforce to null so it is no longer enforced for admins.
                    'settings'=>[
                        'enforce'=>null
                    ],
                    'fields'=>[ // Users should only be able to add remove albums from them selves with no chaining to create, update or delete
                        'albums'=>[
                            'permissive'=>true,
                        ]
                    ],
                    'allowed'=>true,
                ],
                'update'=>[
                    'extends'=>[':admin:create'],
                    'allowed'=>true,
                ],
                'delete'=>[
                    'extends'=>[':admin:create'],
                    'allowed'=>true,
                ],
                'read'=>[ // Same as default create
                    'extends'=>[':admin:create']
                ],
            ],
            'superAdmin'=>[ // can do everything in default, and is allowed to do it when a super admin
                'create'=>[
                    'extends'=>[':admin:create'],
                    'allowed'=>true,
                    'permissive'=>true,
                    'fields'=>[ // Users should only be able to add remove albums from them selves with no chaining to create, update or delete
                        'permissions'=>[ // Users can update their name
                            'permissive'=>true,
                        ],
                        'roles'=>[ // Users can update their job
                            'permissive'=>true,
                        ]
                    ],
                ],
                'update'=>[
                    'extends'=>[':superAdmin:create'],
                ],
                'delete'=>[
                    'extends'=>[':superAdmin:create'],
                ],
                'read'=>[ // Same as default create
                    'extends'=>[':superAdmin:create']
                ],
            ],
            // Below here is for testing purposes only
            'testing'=>[
                'create'=>[
                    'allowed'=>true,
                    'extends'=>[':default:create'],
                ],
                'update'=>[
                    'allowed'=>true,
                    'extends'=>[':default:create'],
                ],
                'delete'=>[
                    'allowed'=>true,
                    'extends'=>[':default:create'],
                ],
                'read'=>[ // Same as default create
                    'extends'=>[':default:create'],
                    'allowed'=>true,
                ],
            ],
        ];
    }

}
```

## User Repository

```
<?php

namespace App\API\V1\Repositories;

use App\API\V1\Entities\User;
use App\Repositories\Repository;
use Doctrine\ORM\Query\Expr;
use TempestTools\Moat\Contracts\RepoHasPermissionsContract;
use TempestTools\Moat\Repository\HasPermissionsQueryTrait;
use TempestTools\Common\Constants\CommonArrayObjectKeyConstants;

/** @noinspection LongInheritanceChainInspection */
class UserRepository extends Repository implements RepoHasPermissionsContract
{
    use HasPermissionsQueryTrait;

	protected /** @noinspection ClassOverridesFieldOfSuperClassInspection */
        $entity = User::class;

    /**
     * @return array
     * @throws \RuntimeException
     */
    public function getTTConfig(): array
    {
        $expr = new Expr();
        /** @noinspection NullPointerExceptionInspection */
        return [
            // Default context that most requests fall back too, and other contexts inherit from.
            'default'=>[
                'read'=>[
                    'query'=>[
                        // Get just the id, name, address, job fields for read actions default.
                        'select'=>[
                            'standardSelect'=>'partial u.{id, name, address, job}'
                        ],
                        'where'=>[
                            // Only retrieve data about the currently logged in user by default.
                            'onlyCurrentUser'=>[
                                'type'=>'and',
                                'value'=>$expr->eq('u.id', $this->getArrayHelper()->parseArrayPath([CommonArrayObjectKeyConstants::USER_KEY_NAME, 'id']))
                            ]
                        ],
                    ],
                    'permissions'=>[
                        'where'=>[
                            'fields'=>[
                                'password'=>[
                                    'permissive'=>false
                                ]
                            ]
                        ]
                    ]
                ],

            ],
            'user'=>[
                'extends'=>[':default']
            ],
            'admin'=>[
                'extends'=>[':default'],
                'read'=>[
                    'query'=>[
                        // When in admin context, no longer only return info about the currently logged in user.
                        'where'=>[
                            'onlyCurrentUser'=>null
                        ],
                    ],
                ],
            ],
            // Below here is for testing purposes only
            'testing'=>[]
        ];
    }
}
```

## User Controller

```
<?php

namespace App\API\V1\Controllers;

use App\API\V1\Repositories\UserRepository;
use App\API\V1\Transformers\UserTransformer;
use TempestTools\Scribe\Orm\Transformers\ToArrayTransformer;

/** @noinspection LongInheritanceChainInspection */
class UserController extends APIControllerAbstract
{

    public function __construct(UserRepository $repo, ToArrayTransformer $arrayTransformer)
    {
        $this->setRepo($repo);
        $this->setTransformer($arrayTransformer);
        parent::__construct();
    }
    /** @noinspection SenselessMethodDuplicationInspection */

    /**
     * @return array
     */
    public function getTTConfig(): array
    {
        // No special rules for this controller
        return [
            'default'=>[
                'GET'=>[],
                'POST'=>[],
                'PUT'=>[],
                'DELETE'=>[]
            ]
        ];
    }

    /**
     * Includes a special me action to get info about the currently logged in user (default functionality of the skeleton)
     * @return \Dingo\Api\Http\Response
     */
    public function me()
	{
		return $this->response->item($this->getUser(), new UserTransformer());
	}
}
```

## User Routes

```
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
            '/contexts/user/users'=> UserController::class
        ]);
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
        ]);
    }
);
```

