# Introduction

The code is written to run as quickly as possible while still offering as rich a feature set as possible.

Great pains have been taken to accelerate the code, especially in blocks that are likely to run multiple times each request.

The only thing higher priority than the quality of the construction of the code is to make it run quickly and efficiently.

Additionally, using Scribe will enforce many ORM best practices, preventing your application from falling victim to many common causes of application slow down.

For instance:
*Batching and chaining allow you to reduce the number of requests that are made to your backend overall enhancing efficiency by eliminating the overhead needed to prepare those additional requests.
*Instead of using eager loading of Entities (which can if used poorly can be a truly massive speed and memory drain) Scribes design encourages fetching all your read results in a single query.
*Scribes toArray functionality, when configured in a recommended manner, prevents unneeded data from being retrieved from the database and transformed for display.
*Scribe automatically detects what entities need to be retrieved from the database as part of your create/update/delete operations, and retrieves them in the minimum number of queries possible, instead of retrieving them one at a time as standard functionality with Doctrine would dictate.
*Scribe internally uses batch transactions to prevent unnecessary connections to the database.
*Caching options allow you to cache your queries and results to speed up retrieval.
