- [The Action Prefab API](#the-action-prefab-api)
- [Creating and Using Actions](#creating-and-using-actions)
- [Action Prefab Permissions](#action-prefab-permissions)

***

## The Action Prefab API

The Action Prefabs API is accessible through the global object `Boneyard.ActionPrefabs`. It possesses 5 fields: `create`, `options`, `register`, `resolve`, and `types`.

`types` lists all of the available Actions. This should always include Generic Actions that are system agnostic, but may also include system specific Actions if there are any implemented for that system.

`create` is a utility function used for creating Action instances by calling it with the desired Action Prefab type and the necessary data for it to be created. This is the preferred way Action instances should be created.

Some Actions have parameters that must be from a specific set of options. These can be viewed through `options`.

Lastly, it is possible to create new Actions by extending the base Action class. These new Action classes should be passed to `register` in order to be added to the API and have their options listed. User-made Actions should be defined in a world script so that they are registered on each client, otherwise they will only be accessible to the local client and inaccessible to non-gamemasters.

## Creating and Using Actions

Actions should be instantiated through the `Boneyard.ActionPrefabs.create` utility function. The function accepts two parameters: the type of the Action to create, and the data required for that Action. The Action class validates the passed data and if no errors are thrown, an instance of the requested Action is returned. The returned Action instance can then be passed to `Boneyard.ActionPrefabs.resolve` along with the document the action should be performed on.

```js
const a_someDamage = Boneyard.ActionPrefabs.create('Damage', { value: 10, type: 'slashing' });
Boneyard.ActionPrefabs.resolve(someActor, a_someDamage);
```

The Action type parameter is a string, but it's recommended to access the string through the `Boneyard.ActionPrefabs.types` rather than using a string literal as the previous example did. It can also be helpful to use JS object destructuring to create identifiers for the Action types.

```js
const actions = Boneyard.ActionPrefabs;
const { Damage } = actions.types;

const a_someDamage = actions.create(Damage, { value: 10, type: 'slashing' });
actions.resolve(someActor, a_someDamage);
```

Some Actions may take other Actions as optional parameters. These sub-Actions are resolved on the same document if certain circumstances are met.

```js
const actions = Boneyard.ActionPrefabs;
const { Damage, Comparison } = actions.types;

// apply 10 slashing damage
const a_someDamage = actions.create(Damage, { value: 10, type: 'slashing' });

// resolve the a_someDamage action if the target's level is 4 or lower
const a_belowLevel4 = actions.create(Comparison, {
    attributePath: 'systems.details.level',
    operation: '<=',
    value: 4,
    trueActions: a_someDamage,
});

actions.resolve(someActor, a_belowLevel4);
```

## Action Prefab Permissions

The nature of Action Prefabs involves modifying documents, including those that a user may not have permissions to modify normally. Some Gamemasters may not wish for their players to be able to use them as a result. A world setting is provided that allows the Gamemaster to restrict usage of Action Prefabs to just Gamemasters, Gamemasters and Trusted Players, or everyone.
