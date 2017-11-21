Scribe Entities work like normal Doctrine Entities but with additional functionality and convenience features built into them.

The additional Entity features are meant to be used with a Scribe extended Repository but can be used on their own as well.

The key difference when using Scribe is that your Entities will be automatically accessed by a Scribe Repository, calling the Entities methods to manipulate the Entity, as well as validating what data can be stored on the Entity, and etc.

To make an Entity work with Scribe it needs a Scribe config. This config is an array that will be returned by a method on your entity. Like so:

```
public function getTTConfig(): array
{
  return [];
}
```

This section will describe what to put in your config in order to control the behavior of the Entity.