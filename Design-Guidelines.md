# Backend
* Give any entity that will be shipped back and forth between the client and a server a globally unique identifier. For example, there should never be a pilot and an engineer with the same ID. At the moment, it is probably fine if ids are only guaranteed to be unique during the lifespan of a node process, but as the game becomes multi-tenant or we begin to add a concept of user accounts these guidelines may change.
* Any interaction involving any entity with an ID must include the ID of the entity
* Always use dependency injection

## Model Entities
* any model entity accessor should return its value immediately, with a return statement
* any model action should return a promise

## Roles
* the constructor should take a single argument, the model