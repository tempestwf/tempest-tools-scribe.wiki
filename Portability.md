# Introduction

Scribe is written with portability in mind. We selected Doctrine 2 as our ORM partially because it is easily usable with many PHP MVC frameworks.

All components in Scribe are coded to an interface, and the interfaces are required by the classes and traits that Scribe uses instead of requiring concrete classes.

Traits are used for functionality that could be moved to equivalent classes in other frameworks, in order to ensure that portability is as easy as possible. The idea being that you could take these traits, and add them to Entities, Repos, and Controllers for other frameworks.

Additionally, most of the logic is encapsulated in helper classes, so that logic is completely independent of any other classes, and can be reused elsewhere with ease.

Wrapper classes are used anywhere that a framework specific class needs to be accessed. Using wrapper classes in this manner allows those classes to be coded to an interface and therefore be exchangeable with wrappers that work with other frameworks.

## First steps to move Scribe to another framework.

If you are interested in moving Scribe functionality to any other framework (another orm, or another mvc framework), note that all the framework specific files are stored in directories that bare the name of the framework. By going through these directories you can easily see what needs to be ported to other frameworks and how to do it.

## If you port Scribe to another framework

It is preferred if you fork from Scribe and add directories that bare the name of the framework you are porting too. That way you can make a simple pull request and we can add your port back to the Scribe main repository with very little trouble.

## What we would like to see

We would love to see Scribe ported to work with Elaquent. Additionally, it would make a lot of sense to port it to work with Doctrine 2 based Zend Framework projects.