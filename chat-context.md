# CICLOS Chat Context

## Project

- Repository: `garnetdawn/CICLOS`
- Workspace: `D:\Github\CICLOS`
- PixiJS game using `pixi.js ^8.22.0` and `pixi-viewport ^7.0.1`
- The implementation is primarily in `src/main.js`, `src/dialogue.js`, `src/modules.js`, and `src/movement.js`.
- Do not run build commands unless the user explicitly asks.
- Keep implementation guidance in chat unless the user explicitly requests edits.

## Completed Work

### Credits Popup

- The credits popup is hidden by default and fades in through an `is-visible` CSS class.
- `CREDITS_POPUP_THRESHOLD` is a single configurable constant in `src/main.js`; it is currently 5.
- The player tracks `leavesEaten` and `leavesFed`.
- The popup threshold uses the combined total: `leavesEaten + leavesFed`.
- Eating a leaf or successfully feeding a leaf to an NPC updates the popup check.
- `#tally` receives a custom ending message when the popup opens.
- Ending priority: 2 eaten + 3 fed NPCs; at least 2 eaten + at least 1 fed NPC; exactly 5 eaten + 0 fed; at most 1 eaten + at least 1 fed.
- The at-least-two ending dynamically names one or more fed NPCs.
- The `Continue` button removes the `is-visible` class and fades the popup away.

### On-Screen Guidance

- The HTML `#guidance` element is positioned at the top of the screen.
- Guidance uses CSS `.is-visible` switching with 450 ms fades.
- The first message appears 2 seconds after player spawning:
  `Hunger hits... find the golden glow.`
- The first message remains visible for 5 seconds, then fades out.
- The second message appears 10 seconds after the first fade completes:
  `Others hunger too...`
- The second message also remains visible for 5 seconds before fading out.

### Logo

- Discussed logo entrance and exit animation approaches.
- Preferred behavior is position-based slide animation from above, rather than scale animation.
- Fade/blur can be combined with movement for the exit.
- No current logo implementation details should be assumed beyond that preference.

### Leaves and Player Interaction

- A reusable Eat/Grab leaf interaction was implemented.
- Eat reuses the leaf eating behavior.
- Grab attaches a leaf to the player.
- Grabbed leaves are randomized in placement, rotation, and 0-15% scale reduction.
- Leaves can be fed to nearby NPCs.
- The old player-spawn leaf loop was removed.
- `spawnLeaves()` in `src/main.js` creates leaves from `leafPositions`.
- Leaf spawning is intended to occur only once for the Owl during the current page/session.

### NPC Dialogue System

- `NpcDialogueManager` in `src/dialogue.js` provides reusable NPC dialogue trees.
- Dialogue supports:
  - Multiple NPC registrations
  - Multiple start nodes
  - Runtime NPC state
  - Conditional nodes and choices
  - Attention range sprites
  - Fixed answer sprites on `app.stage`
  - Multi-icon speech sequences
  - Crossfade timing
  - Player movement pause and restoration

### Dialogue State

NPC state starts with:

```js
{
    met: false,
    fed: false,
    flags: {}
}
```

The manager also tracks player flags separately.

### Dialogue Layout

- Speech and attention sprites are stage-safe and do not move the viewport.
- Answer icons are stage-level UI.
- Answer layout is configurable with:
  - `answerSpacing`
  - `answerBottomOffset`
- Answer icons are horizontally separated and positioned near the lower center of the screen.

### Multi-Icon Dialogue

Speech nodes support either:

```js
icon: 'friend'
```

or:

```js
icons: ['friend', 'sad', 'what']
```

The sequence holds each icon briefly, crossfades between icons, reveals answers after the sequence, and stops on the final icon.

Timing can be configured per node or by manager defaults:

- `iconHoldDuration`
- `iconFadeDuration`

### Icon Pool

The main icon map currently includes:

- `eat`
- `grab`
- `yes`
- `no`
- `sad`
- `friend`
- `friendWhat`
- `what`
- `foodWhat`
- `redWhat`
- `foodGlow`
- `leafGlow`, currently aliased to `foodGlowTex`

Use an exact key from this map in `icon`, `icons`, or `attention.icon`.

### Owl Reward Effect

The Owl dialogue choice can contain:

```js
effects: [{ type: 'spawnLeaves' }]
```

The effect is handled in `NpcDialogueManager.applyEffects()` and calls `onSpawnLeaves` from `main.js`.

The one-time guard is stored per Owl in:

```js
registration.state.flags.leavesSpawned
```

It is set after `spawnLeaves()` succeeds.

The main manager setup passes:

```js
onSpawnLeaves: () => spawnLeaves()
```

### Movement Fix

Player movement is disabled for dialogue by setting `player.move = false`.

Before dialogue, `moveBeforeConversation` is saved and restored when dialogue closes.

`cancelScriptedTarget()` is called when dialogue opens so a click target does not continue pushing the viewport.

The idle-center reset bug was fixed: the idle center no longer resets to the player every frame while movement is paused.

## Existing Dialogue Condition Syntax

Conditions live in a `when` object and are combined with AND.

```js
{
    icon: 'leafGlow',
    next: 'offerFood',
    when: {
        player: {
            carryingLeaf: true
        }
    }
}
```

Supported player conditions are:

- `segmentsAtLeast`
- `segmentsAtMost`
- `leavesEatenAtLeast`
- `carryingLeaf`
- `flags`

Player conditions can be combined:

```js
when: {
    player: {
        carryingLeaf: true,
        leavesEatenAtLeast: 2,
        segmentsAtLeast: 3,
        segmentsAtMost: 6,
        flags: {
            exampleFlag: true
        }
    }
}
```

NPC conditions use the NPC state:

```js
when: {
    npc: {
        met: true,
        fed: false,
        flags: {
            exampleFlag: true
        }
    }
}
```

These conditions can be used on:

- `starts` entries
- Nodes
- Choices

To require no carried leaf:

```js
carryingLeaf: false
```

## Attention Icons

The attention icon is currently global to the NPC tree, not conditional by node.

Example:

```js
attention: {
    icon: 'what',
    range: 450
}
```

Supported attention fields are:

- `icon`
- `range`
- `scale`

The sprite fades in when entering range and fades out when leaving range.
It is attached to `app.stage`, not the viewport, and positioned from the NPC face bounds.

Node-based conditional attention balloons are currently not implemented.

## Tree Requirements

Each dialogue node needs:

- A valid `icon` or a non-empty `icons` array
- One or two choices
- Valid icon keys
- Valid `next` node references

Example:

```js
nodes: {
    exampleNode: {
        icon: 'what',
        choices: [
            { icon: 'yes', next: 'nextNode' },
            { icon: 'no' }
        ]
    }
}
```

New nodes can be added freely if they satisfy those requirements.

## Current Owl Tree

The Owl tree in `src/dialogue.js` currently demonstrates:

- First meeting
- Return visits
- Food-offer dialogue
- Conditional feed state
- Multi-icon speech
- A leaf-spawn reward effect
- One or two answer choices

The Owl reward choice should use the effect syntax, not the corrected player condition syntax, for example:

```js
{
    icon: 'foodGlow',
    effects: [{ type: 'spawnLeaves' }]
}
```

## Dialogue Effects

The existing effect types are:

- `feedNpc`
- `spawnLeaves`
- `setNpcFlag`
- `setPlayerFlag`

Unknown effects intentionally throw an explicit error.

Example:

```js
effects: [
    { type: 'setNpcFlag', flag: 'exampleFlag', value: true },
    { type: 'setPlayerFlag', flag: 'exampleFlag', value: true }
]
```
