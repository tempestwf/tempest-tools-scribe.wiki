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

The top-level keys in the returned array are generally the Config Contexts. The next key down relates to the mode that the Entity is being accessed in.

There are 4 modes:

* **create** -- this means a new Entity is being created
* **read** -- this means the Entity is being retrieved but is not being modified
* **update** -- this means the Entity is being 