- [Damage](#damage)
- [Healing](#healing)
- [SavingThrow](#savingthrow)
- [AbilityCheck](#abilitycheck)
- [SkillCheck](#skillcheck)
- [CreatureType](#creaturetype)

***

These Action Prefabs are built for the DnD5e system for FoundryVTT. When DnD5e is the active game system, these Actions are made available. 

## Damage

The Damage Action takes a value and damage type and applies that damage, accounting for resistance, immunity, and vulnerability.

```js
class Damage extends Action {
    /**
     * @param {object} data
     * @param {string} data.damageType
     * @param {number} data.value
     * @param {boolean} [data.print]
     */
    constructor(data)
        
    static options = {
        get damageTypes() {
            return Object.keys(CONFIG.DND5E.damageTypes);
        },
    };
}

// Example Damage
actions.create(Damage, {
    value: 15,
    damageType: 'acid'
});
```

## Healing

The Healing Action extends the Damage Action, but rather than taking a damage type and subtracting health, it instead adds health to the target.

```js
class Healing extends Action {
    /**
     * @param {object} data
     * @param {number} data.value
     * @param {boolean} [data.print]
     */
    constructor(data)
}

// Example Healing
actions.create(Healing, { value: 10 });
```

## SavingThrow

The SavingThrow Action extends an abstract class Roll5E which itself extends the Roll Action. This Action takes the type of saving throw, the dc, and an optional bonus and makes the saving throw and resolves sub-Actions based on the result of the roll.

```js
class SavingThrow extends Roll5E {
    /**
     * @param {object} data
     * @param {string} data.type
     * @param {number} [data.bonus]
     * @param {number} data.dc
     * @param {Action|Action[]} [data.trueActions]
     * @param {Action|Action[]} [data.falseActions]
     * @param {boolean} [data.print]
     */
    constructor(data) 

    static options = {
        get type() {
            return Object.keys(CONFIG.DND5E.abilities);
        },
    };
}

// Example SavingThrow
actions.create(SavingThrow, {
    type: 'dex',
    dc: 10,
    trueActions: [halfDamage],
    falseActions: [fullDamage, conditionAction]
});
```

## AbilityCheck

The AbilityCheck Action extends the Roll5E Action just like the SavingThrow Action and works in the same way, with the only difference being the type of roll made.

```js
class AbilityCheck extends Roll5E {
    /**
     * @param {object} data
     * @param {string} data.type
     * @param {number} [data.bonus]
     * @param {number} data.dc
     * @param {Action|Action[]} [data.trueActions]
     * @param {Action|Action[]} [data.falseActions]
     * @param {boolean} [data.print]
     */
    constructor(data) 

    static options = {
        get type() {
            return Object.keys(CONFIG.DND5E.abilities);
        },
    };
}

// Example AbilityCheck
actions.create(AbilityCheck, {
    type: 'cha',
    dc: 12,
    trueActions: statusAction
});
```

## SkillCheck

The SkillCheck Action functions the same way as both the AbilityCheck and SavingThrow Actions.

```js
class SkillCheck extends Roll5E {
    /**
     * @param {object} data
     * @param {string} data.type
     * @param {number} [data.bonus]
     * @param {number} data.dc
     * @param {Action|Action[]} [data.trueActions]
     * @param {Action|Action[]} [data.falseActions]
     * @param {boolean} [data.print]
     */
    constructor(data) 

    static options = {
        get type() {
            return Object.keys(CONFIG.DND5E.skills);
        },
    };
}

// Example SkillCheck
actions.create(SkillCheck, {
    type: 'ath',
    dc: 15,
    trueActions: statusAction,
    failActions: damageAction
});
```

## CreatureType

The CreatureType Action extends the Comparison Action. It takes one or more creature types as parameters and resolves sub-Actions based on whether the creature type of the actor is included among them.

```js
class CreatureType extends Comparison {
    /**
     * @param {object} data
     * @param {string|string[]} data.type
     * @param {Action|Action[]} [data.trueActions]
     * @param {Action|Action[]} [data.falseActions]
     */
    constructor(data)

    static options = {
        get creatureTypes() {
            return Object.keys(CONFIG.DND5E.creatureTypes);
        },
    };
}

// Example CreatureType
actions.create(CreatureType, {
    type: ['celestial', 'elemental'],
    trueActions: healingAction,
    falseActions: [damageAction, statusAction]
});
```