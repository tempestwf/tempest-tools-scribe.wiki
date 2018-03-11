# Introduction

Scribe allows you to place Mutators (which are closures) and Closures (which refers to a closure used for validation/verification of data in your TTCongifs).

A Mutator (closure) is used to modify something before or after it's been initially processed. 

A Closure is used to validation/verification of data before it is processed.

To make a closure return an error just return "false" from the closure, or throw a custom exception, however you see fit. Otherwise return true to allow code execution to continue.

The advantage of using Mutators and Closures over using standard Event Driven Design is that Mutators and Closures are context specific. That is to say that you put different Mutators and Closures, and or enable and disable them depending on the context of the request.

For more information on what context is in Scribe see here:

[Key-Configuration-Concepts](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts)

The places that you can put Mutators and Closures are described elsewhere in the documentation:

[Setting-up-Your-Repositories](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-up-Your-Repositories)
[Setting-Up-Your-Entities](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-Up-Your-Entities)

This section of the guide will explain what values are passed to various Mutators and Closures.