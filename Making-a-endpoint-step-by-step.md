# Introduction

This section will serve as a checklist for everything you might do while setting up an endpoint, with links the appropriate documentation. **Please keep in mind that generally, you will not have to do all the steps, or even a high number of them to make an endpoint, but all steps are listed (including the optional ones) for posterity.** Optional steps are in _italics_.

### 1. Follow the [Quick Start Rapid Prototyping](https://github.com/tempestwf/tempest-tools-scribe/wiki/Quick-Start---Rapid-Prototyping) guide.

This guide will walk you through step by step creating an endpoint. At the end of the guide, you will have an endpoint that is fully open so the frontend developers can start using it right away.

### 2. Improve your Entity. Follow the [Setting Up Your Entities](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-Up-Your-Entities) guide see all the options.

A. Make sure all the appropriate [Contexts](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts#contextual-config) are set up.

B. Make sure all your [inheritance](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts#extendability) is set up between the contexts.

C. Make sure your configuration blocks account for [Modes](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-Up-Your-Entities#modes)

D. Make sure all your permissions are in place.

i. Make sure that the right mode/context combo has the correct [allowed](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts#allowed) blocks.

ii. Make sure that your [permissive permissions ](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts#permissive-permissions) are set up right.

iii. Add any [enforcement](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-Up-Your-Entities#enforce-mixed-optional) rules if needed.

iv. Put in any [input validation](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-Up-Your-Entities#validate-array-optional) rules are in place.

v. Add in any [assignment](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-Up-Your-Entities#assign-array-optional) rules if needed.

vi. Add in any [chaining](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-Up-Your-Entities#chain-array-optional) rules if needed.

vii. Put in any custom [closures](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts#closure) for validation if needed

E. Put in content substitution rules if needed on your entity.

i. Put in simple [substitution](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-Up-Your-Entities#setto-mixed-optional) rules if needed

ii. Put in [mutators](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts#mutate) if needed

F. Define what will be returned when a [standard transformation](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-Up-Your-Entities#toarray-array-optional) of the entity is run to return it to the frontend if needed.

G. Put in any [event listeners](https://github.com/tempestwf/tempest-tools-scribe/wiki/Using-Scribes-Event-Driven-Design#entity-events) for the entity if needed

H. If you want your entity to automatical send messages to users use [raven](https://github.com/tempestwf/tempest-tools-raven/wiki/Adding-notifications-to-a-Scribe-config).

### 3. Improve your repository by following the [repository guide](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-up-Your-Repositories#options).

A. Set up your [Contexts](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts#contextual-config).

B. Set up your [modes](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-up-Your-Repositories#config-modes) blocks in the config.

C. Make sure all your [inheritance](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts#extendability) is set up between the contexts.

D. Set up your [query blocks](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-up-Your-Repositories#query-block-array-optional) for read operations.

E. Make sure [permissions](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-up-Your-Repositories#permissions-block-array-optional) are set up for what a user can do in terms of filtering and ordering the results

F. Add any [options](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-up-Your-Repositories#options) if needed.

G. Add any needed [event listeners](https://github.com/tempestwf/tempest-tools-scribe/wiki/Using-Scribes-Event-Driven-Design#repository-events).

### Improve your controller using the [controller guide](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-up-Your-Controllers).

A. Make sure all the appropriate [Contexts](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts#contextual-config) are set up.

B. Make sure all your [inheritance](https://github.com/tempestwf/tempest-tools-scribe/wiki/Key-Configuration-Concepts#extendability) is set up between the contexts.

C. Make sure your configuration blocks account for [Modes](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-up-Your-Controllers#config-modes)

D. Set up [transaction level](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-up-Your-Controllers#transaction-boolean-default-to-false) if needed.

E. Set up [overrides](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-up-Your-Controllers#overrides-array-optional) if needed. (this is used to override settings on the repo level if needed).

G. Set up your [transformer settings](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-up-Your-Controllers#transformersettings-array-optional) if needed. (this is used changing the settings of the entity transformer code)

H. Set up your [resource id conversion](https://github.com/tempestwf/tempest-tools-scribe/wiki/Setting-up-Your-Controllers#resourceidconversion-array-optional) if needed. (this is used for taking url placeholders, and converting them to query placeholders)