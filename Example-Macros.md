Some of these example macros use the [Boneyard Template Tools](https://github.com/operation404/boneyard-template-tools) module to do things like preview template placement and run Action Prefabs on all of the tokens inside of a template.

```js
/*
    Each token in the radius is examined. If they aren't friendly, use the actor
    of those tokens to make a Con Save and deal some damage if they fail.
*/
const actions = Boneyard.ActionPrefabs;
const { Damage, SavingThrow, Disposition, TokenActor } = actions.types;

const template = await Boneyard.TemplateTools.preview({ t: 'circle', distance: 20 }, { interval: 1 });

// Deal 12 cold damage to the actor
const a_someDamage = actions.create(Damage, {
    value: 12,
    damageType: 'cold',
    print: true,
});

// Actor makes a DC 12 Con Save with a +3 bonus mod, taking damage on a failure
const a_conSave = actions.create(SavingThrow, {
    type: 'con',
    dc: 12,
    bonus: 3,
    falseActions: a_someDamage,
    print: true,
});

// The actor attached to the token makes a Con Save
const a_onTokenActor = actions.create(TokenActor, {
    actions: a_conSave,
});

// Only affect tokens that aren't friendly
const a_onNotFriendly = actions.create(Disposition, {
    operation: '!=',
    value: 'FRIENDLY',
    trueActions: a_onTokenActor,
});

await template.actionOnTokens(a_onNotFriendly);
template.delete();
```

```js
/*
    Apply some damage and the bleeding status to all tokens in the template.
*/
const actions = Boneyard.ActionPrefabs;
const { Damage, ActiveEffect } = actions.types;

const template = await Boneyard.TemplateTools.preview({ t: 'circle', distance: 20 }, { interval: 1 });

// Apply an Active Effect called Bleeding
const a_bleedAE = actions.create(ActiveEffect, {
    operation: 'apply',
    effectData: {
        icon: 'icons/svg/blood.svg',
        name: 'Bleeding',
        statuses: ['bleeding'],
    },
    print: true,
});

// Deal 20 slashing damage
const a_slashDamage = actions.create(Damage, {
    value: 20,
    damageType: 'slashing',
    print: true,
});

await template.actionOnTokenActors([a_slashDamage, a_bleedAE]);
template.delete();
```

```js
/*
    Example of a macro casting a 5e fireball.
*/
const actions = Boneyard.ActionPrefabs;
const { Damage, SavingThrow } = actions.types;

const template = await Boneyard.TemplateTools.preview({ t: 'circle', distance: 20 }, { interval: 1 });

const roll = await new Roll('8d6').roll();
const damage = roll.total;
await roll.toMessage();

await template.actionOnTokenActors(
    actions.create(SavingThrow, {
        type: 'dex',
        dc: 12,
        trueActions: actions.create(Damage, { value: Math.floor(damage / 2), damageType: 'fire', print: true }),
        falseActions: actions.create(Damage, { value: damage, damageType: 'fire', print: true }),
        print: true,
    })
);

template.delete();
```


