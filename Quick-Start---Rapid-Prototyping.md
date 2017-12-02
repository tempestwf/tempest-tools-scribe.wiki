# 0 Understand the Basics

For an understanding of the high-level concepts involved see here:

[Contextual,-Extendable-Configurations-and-More](https://github.com/tempestwf/tempest-tools-scribe/wiki/Contextual,-Extendable-Configurations-and-More)

[Key-Configuration-Concepts](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts)

# 1 the Skeleton

The best place to start making a Scribe project is the Tempest Tools Skeleton project. It includes installation instructions in it's readme, it also has a vanilla branch if you want to make a project with out of the tests, or test related code in it.

[tempest-tools-skeleton](https://github.com/tempestwf/tempest-tools-skeleton)

# 2 the Entities

Make your entities as normal with a few small changes:

To use Scribe functionality Entities must extend: "TempestTools\Scribe\Laravel\Doctrine\EntityAbstract"

Entities need a getTTConfig method. Ideally, it should have a default context and placeholders for each mode.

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

This will make an entity that is up for anything when the default context.

For info on how contexts work and how to build more functionality into your entities see here:

[Setting-Up-Your-Entities](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-Up-Your-Entities)

If you want to make building your entities as painless as possible I recommend the Skipper project:

[www.skipper18.com](https://www.skipper18.com/en/frameworks/doctrine2)

# 3 the Repositories

A Scribe Repository must extend "TempestTools\Scribe\Doctrine\RepositoryAbstract", or in the Skeleton application it can extend "App\Repositories\Repository".

It also needs a getTTConfig method. Ideally, it should have a placeholder for "default" context and "read" mode.

```
public function getTTConfig(): array
{
	return [
		'default'=>[
			'read'=>[
			]
		],
	];
}
```


