This section describes the key concepts that Scribe configurations use.

# Extendability

All Scribe configs are extendable. This means that any block in your config, can extend 1 or more blocks elsewhere in the config.

To make a block of your configuration extend another block/s include an 'extends' key. This key's value should be an array, which each element in the array is a string path to another block of the config.

This is handled internally by the Tempest Tools Array Helper functionality:

[ArrayHelpers](https://github.com/tempestwf/tempest-tools-common/wiki/ArrayHelpers)

Here is the simple example of the Tempest Tools Common Docs for blocks of an array that extend other blocks.

```
[
  'base'=> [
  'extends'=>[]
  ],
  'one'=> [
    'extends'=>[':base']
  ],
  'two'=> [
    'extends'=>[':one']
  ],
  'three'=> [
    'extends'=>[':two', ':four']
  ],
  'four'=> [
  'extends'=>[]
  ]
]
```


