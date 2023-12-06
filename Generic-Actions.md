- [Comparison](#comparison)
- [UpdateDoc](#updatedoc)
- [Roll](#roll)
- [ActiveEffect](#activeeffect)
- [StatusEffect](#statuseffect)
- [Disposition](#disposition)
- [TokenActor](#tokenactor)

***

Generic Actions are built to be system agnostic. They can be used with any system as a result, but are also more limited in what they can accomplish. A system-specific action to handle applying damage to an actor may only require a single data parameter, whereas doing the same thing with a generic Action may require more parameters as well as specifying an attribute path to modify.

## Comparison

The Comparison Action looks at an attribute path and compares it to a passed value, executing sub-Actions based on the result of the comparison if any were passed.

```js
class Comparison extends Action {
    /**
     * @param {object} data
     * @param {string} data.operation
     * @param {string} data.attributePath
     * @param {!*} data.value
     * @param {Action|Action[]} [data.trueActions]
     * @param {Action|Action[]} [data.falseActions]
     */
    constructor(data)
    
    static options = {
        operations: {
            // a is the attribute value, b is passed val
            '=': (a, b) => a === b,
            '!=': (a, b) => a !== b,
            '>': (a, b) => a > b,
            '<': (a, b) => a < b,
            '>=': (a, b) => a >= b,
            '<=': (a, b) => a <= b,
            'includes': (a, b) => a.includes(b),
            'in': (a, b) => b.includes(a),
            'hasKey': (a, b) => a.hasOwnProperty(b),
            'isKey': (a, b) => b.hasOwnProperty(a),
        },
    };    
}

// Example Comparison
actions.create(Comparison, {
    operation: '<=',
    attributePath: 'system.hd',
    value: 5,
    trueActions: [actionA, actionB],
});
```

## UpdateDoc

The UpdateDoc Action takes an attribute path and either replaces it or adds a passed value to it. The attribute and the passed value must be the same type.

```js
class UpdateDoc extends Action {
    /**
     * @param {object} data
     * @param {string} attributePath
     * @param {string} operation
     * @param {!*} value
     */
    constructor(data)

    static options = {
        operations: {
            replace: (val) => val,
            add: (val, orig) => orig + val,
        },
    };    
}

// Example UpdateDoc
actions.create(UpdateDoc, {
    operation: 'replace',
    attributePath: 'system.hd',
    value: 8
});
```

## Roll

The Roll Action takes a roll string, evaluates it, and then compares the roll total against the passed value and executing sub-Actions if any were passed.

```js
class Roll extends Action {
    /**
     * @param {object} data
     * @param {string} data.rollStr
     * @param {string} data.operation
     * @param {number} data.value
     * @param {Action|Action[]} [data.trueActions]
     * @param {Action|Action[]} [data.falseActions]
     * @param {boolean} [data.print]
     */
    constructor(data)

    static options = {
        operations: {
            '=': (a, b) => a === b,
            '!=': (a, b) => a !== b,
            '>': (a, b) => a > b,
            '<': (a, b) => a < b,
            '>=': (a, b) => a >= b,
            '<=': (a, b) => a <= b,
        },
    };
}

// Example Roll
actions.create(Roll, {
    rollStr: '1d20+5',
    operation: '>=',
    value: 10,
    falseActions: someAction
});
```

## ActiveEffect

The ActiveEffect Action takes the data to create one or more ActiveEffect embedded documents, and either applies, removes, or toggles the effects. The passed effect data must have the same name and statuses of an effect already on the actor in order to be matched for removal or toggling. If applying effects and an already present effect matches a new one, the existing effect is instead updated with the new data.

```js
class ActiveEffect extends Action {
    /**
     * @param {object} data
     * @param {string} data.operation
     * @param {object|object[]} data.effectData
     * @param {boolean} [data.print]
     */
    constructor(data)

    static options = {
        operations: {
            apply: async (actor, newEffects, existingEffects, print) => { ... },
            remove: async (actor, newEffects, existingEffects, print) => { ... },
            toggle: async (actor, newEffects, existingEffects, print) => {
                this.options.operations.apply(actor, newEffects, [], print);
                this.options.operations.remove(actor, null, existingEffects, print);
            },
        },
    };
}

// Example ActiveEffect
actions.create(ActiveEffect, {
    operation: 'toggle',
    effectData: {
        icon: 'icons/svg/blood.svg',
        name: 'Bleeding',        
        statuses: ['bleeding']
    }
});
```

## StatusEffect

The StatusEffect Action extends the ActiveEffect Action, but uses the preset game statuses instead of requiring ActiveEffect data. The names of the statuses are passed as strings to create the Action.

```js
class StatusEffect extends ActiveEffect {
    /**
     * @param {object} data
     * @param {string} data.operation
     * @param {string|string[]} data.statuses
     * @param {boolean} [data.print]
     */
    constructor(data)
    
    static options = {
        get statusEffect() {
            return CONFIG.statusEffects.map((e) => e.id);
        },
    };
}

// Example StatusEffect
actions.create(StatusEffect, {
    operation: 'remove',
    statuses: 'dead'
});
```

## Disposition

The Disposition Action extends the Comparison Action, but specifically looks at the disposition attribute of a token document. `value` must be a string matching one of the token dispositions defined by `CONST.TOKEN_DISPOSITIONS`.

```js
class Disposition extends Comparison {
    /**
     * @param {object} data
     * @param {string} data.operation
     * @param {string} data.value
     * @param {Action|Action[]} [data.trueActions]
     * @param {Action|Action[]} [data.falseActions]
     */
    constructor(data)

    static options = {
        get tokenDisposition() {
            return CONST.TOKEN_DISPOSITIONS;
        },
        operations: {
            '=': (a, b) => a === b,
            '!=': (a, b) => a !== b,
            '>': (a, b) => a > b,
            '<': (a, b) => a < b,
            '>=': (a, b) => a >= b,
            '<=': (a, b) => a <= b,
        },
    };
}

// Example Disposition
actions.create(Disposition, {
    operation: '=',
    value: 'FRIENDLY',
    trueActions: actionA,
    falseActions: actionB
});
```

## TokenActor

The TokenActor Action is a utility Action meant to be used as an intermediate step between Actions that operate on a token document and sub-Actions that operate on the actor document belonging to the aforementioned token.

```js
class TokenActor extends Action {
    /**
     * @param {object} data
     * @param {Action|Action[]} data.actions
     */
    constructor(data)
}

// Example TokenActor
actions.create(TokenActor, {
    actions: [actorActionA, actorActionB],
});
```