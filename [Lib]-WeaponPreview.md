# Overview

This library allows for easily adding icons to the board for weapon attacks. This was originally created by [Lemonymous here](https://github.com/Lemonymous/ITB-LemonymousMods/blob/master/scripts/libs/weaponPreview.lua) and then I updated it to support adding images in skill build events/hooks via `executeWithState`, adding two click weapon support, and multi-icon grouping and tooltips.

Any issues or concerns? Join the [Redacted Rice Discord](https://discord.gg/CNjTVrpN4v) and @Das Keifer

# Table of Contents

* [weaponPreview](#weaponPreview)
    * [AddAnimation](#AddAnimation)
    * [AddColor](#AddColor)
    * [AddDamage](#AddDamage)
    * [AddDelay](#AddDelay)
    * [AddDesc](#AddDesc)
    * [AddEmitter](#AddEmitter)
    * [AddFlashing](#AddFlashing)
    * [AddFunction](#AddFunction)
    * [AddImage](#AddImage)
    * [AddSimpleColor](#AddSimpleColor)
    * [ClearMarks](#ClearMarks)
    * [ExecuteWithState](#ExecuteWithState)
    * [GetQueuedSkillEffectMarker](#GetQueuedSkillEffectMarker)
    * [GetQueuedFinalEffectMarker](#GetQueuedFinalEffectMarker)
    * [GetSkillEffectMarker](#GetSkillEffectMarker)
    * [GetFinalEffectMarker](#GetFinalEffectMarker)
    * [GetGroupData](#GetGroupData)
    * [GetTargetAreaMarker](#GetTargetAreaMarker)
    * [GetSecondTargetAreaMarker](#GetSecondTargetAreaMarker)
    * [IsQueuedSkillEffectMarker](#IsQueuedSkillEffectMarker)
    * [IsQueuedFinalEffectMarker](#IsQueuedFinalEffectMarker)
    * [IsSkillEffectMarker](#IsSkillEffectMarker)
    * [IsFinalEffectMarker](#IsFinalEffectMarker)
    * [IsTargetAreaMarker](#IsTargetAreaMarker)
    * [IsSecondTargetAreaMarker](#IsSecondTargetAreaMarker)
    * [RegisterGroup](#RegisterGroup)
    * [ResetQueuedSkillEffectTimer](#ResetQueuedSkillEffectTimer)
    * [ResetQueuedFinalEffectTimer](#ResetQueuedFinalEffectTimer)
    * [ResetSkillEffectTimer](#ResetSkillEffectTimer)
    * [ResetFinalEffectTimer](#ResetFinalEffectTimer)
    * [ResetTargetAreaTimer](#ResetTargetAreaTimer)
    * [ResetSecondTargetAreaTimer](#ResetSecondTargetAreaTimer)
    * [SetLooping](#SetLooping)
* [Constants](#Constants)
    * [STATE_NONE](#STATE_NONE)
    * [STATE_SKILL_EFFECT](#STATE_SKILL_EFFECT)
    * [STATE_TARGET_AREA](#STATE_TARGET_AREA)
    * [STATE_QUEUED_SKILL](#STATE_QUEUED_SKILL)
    * [STATE_SECOND_TARGET_AREA](#STATE_SECOND_TARGET_AREA)
    * [STATE_FINAL_EFFECT](#STATE_FINAL_EFFECT)
    * [STATE_QUEUED_FINAL_EFFECT](#STATE_QUEUED_FINAL_EFFECT)
    * [DEFAULT_MULTI_ICON](#DEFAULT_MULTI_ICON)
* [events](#events)
    * [onQueuedSkillEffectHidden](#onQueuedSkillEffectHidden)
    * [onQueuedSkillEffectShown](#onQueuedSkillEffectShown)
    * [onQueuedFinalEffectHidden](#onQueuedFinalEffectHidden)
    * [onQueuedFinalEffectShown](#onQueuedFinalEffectShown)
    * [onSkillEffectHidden](#onSkillEffectHidden)
    * [onSkillEffectShown](#onSkillEffectShown)
    * [onFinalEffectHidden](#onFinalEffectHidden)
    * [onFinalEffectShown](#onFinalEffectShown)
    * [onTargetAreaHidden](#onTargetAreaHidden)
    * [onTargetAreaShown](#onTargetAreaShown)
    * [onSecondTargetAreaHidden](#onSecondTargetAreaHidden)
    * [onSecondTargetAreaShown](#onSecondTargetAreaShown)

&nbsp;

# `weaponPreview`

A library with methods that can be used in non-queued skills' GetTargetArea and GetSkillEffect methods; and in queued skills' GetSkillEffect method.

The methods adds preview marks on the in-game board when activating the skills. Since they only adds to the preview, the effects they display will not alter the board state when the skill is used. This can be useful to for example add back lost information due to having coded parts of the skill within scripts, which won't display by default.

It can also be used to add animations, emitters or other cool effects to the attack preview.

When using several methods (like two animations) for the same skill, it is possible to run them on top of each other, or to run them in sequence, depending on how you set it up.

Queued marks are stored by attacker pawn id. They fully display while hovering that attacker, or while hovering any tile that has one of that attack’s marks. Pass `alwaysShow = true` on mark methods to keep a queued mark visible without hover.

The library also comes with a set of functions and events that can be used to get information about the current state of which unit is marking the board and with what weapon.

## Terminology:

### `preview`
The collection of all `mark`s added during a GetTargetArea or GetSkillEffect

### `mark`
Calling any of the methods starting with `Add-` adds a `mark` to the `preview`

### `length`
`mark`s can have a `length`. Most marks has a `length` of zero (`0`). The total `length` of the `preview` will be the smallest `length` needed to contain all `mark`'s `lengths`. If all `mark`s starts at the same time, the total `length` will be the largest `length` of any `mark`.

Methods that can add length:
| method |
| - |
| [AddDelay](#AddDelay) |
| [AddAnimation](#AddAnimation) |

### `duration`
`mark`s can have a `duration`. If not specified, it is `infinite`. The `duration` is what specifies how long the `mark` will be displayed from when it starts playing. `duration` does not change `length`.

### `delay`
`delay` can be added to the `preview` to space out when the next `mark` added will begin playing. This will also space out `mark`s so the total `length` of the `preview` will increase.

Methods that can add delay:
| method |
| - |
| [AddDelay](#AddDelay) |
| [AddAnimation](#AddAnimation) |

### `loop`
By default the `preview` will be looping. This can be disabled with [SetLooping](#SetLooping)(false). Animations with the animation field `Loop` set to `true` will loop for the entire `preview` regardless however.

&nbsp;

## `AddAnimation`

- `void` &nbsp; `weaponPreview:AddAnimation(point, animation, delay, groupId, description, alwaysShow)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `point` | Point | The location on the board to add the animation |
| `animation` | string | The name of the animation in the `ANIMS` table |
| `delay` | number | (Optional) Pass `ANIM_DELAY` to add a delay equal to the duration of this animation |
| `groupId` | string | (Optional) Group Id so if there is more than one in the group, the multi icon will show instead |
| `description` | string | (Optional) Description to display in the tool tip |
| `alwaysShow` | boolean | (optional) If `true`, this mark stays visible in **queued** previews without hovering the attacker/tile. Default `false`. |


&nbsp;

Adds a [mark](#mark) to the [preview](#preview), playing an `animation` on a `point` on the board. Most animations should work out of the box.

If the animation's field `Loop` is equal to `true`, the animation will play for the entire [preview](#preview).

The [duration](#duration) and [length](#length) of this [mark](#mark) is defined by the total length of the animation in the `ANIMS` table.

If `ANIM_DELAY` is passed as Argument #3, then a [delay](#delay) will be added before the next [mark](#mark)

Example:
```lua
local point = Point(0, 0) 
local anim = "FireBack" 
weaponPreview:AddAnimation(point, anim)
```

&nbsp;

## `AddColor`

- `void` &nbsp; `weaponPreview:AddColor(point, gl_color, duration, alwaysShow)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `point` | Point | The location on the board to display the color |
| `gl_color` | GL_Color | The color to display |
| `duration` | number | (Optional) The duration to display the color. Defaults to `infinite` |
| `alwaysShow` | boolean | (optional) Queued marks stay visible without hover. Default `false`. |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), displaying a color on a `point` on the board.

Example:
```lua
local point = Point(0, 0) 
local color = GL_Color(255, 255, 255, 255) 
weaponPreview:AddColor(point, color)
```

&nbsp;

## `AddDamage`

- `void` &nbsp; `weaponPreview:AddDamage(spaceDamage, duration, alwaysShow)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `spaceDamage` | SpaceDamage | The SpaceDamage object to display |
| `duration` | number | (Optional) The duration to display the SpaceDamage object. Defaults to `infinite` |
| `alwaysShow` | boolean | (optional) Queued marks stay visible without hover. Default `false`. |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), displaying a SpaceDamage object on the board.

Example:
```lua
local point = Point(0, 0) 
local damage = 2 
local spaceDamage = SpaceDamage(point, damage) 
weaponPreview:AddDamage(spaceDamage)
```

&nbsp;

## `AddDelay`

- `void` &nbsp; `weaponPreview:AddDelay(delay)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `delay` | number | The delay to wait before displaying the next mark |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), adding a delay before the next [mark](#mark), and has a [length](#length) of the same amount.

Example:
```lua
local delayInSeconds = 1 
weaponPreview:AddDelay(delayInSeconds)
```

&nbsp;

## `AddDesc`

- `void` &nbsp; `weaponPreview:AddDesc(point, desc, isDeadly, duration, alwaysShow)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `point` | Point | The location on the board to display the tile description |
| `desc` | string | The description to display for the tile |
| `isDeadly` | boolean | (Optional) Whether to mark the tile as deadly or not. Defaults to `true` |
| `duration` | number | (Optional) The duration to display the description object. Defaults to `infinite` |
| `alwaysShow` | boolean | (optional) Queued marks stay visible without hover. Default `false`. |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), displaying a description for the specified tile.

Example:
```lua
local point = Point(0, 0) 
local description = "This is a dangerous tile" 
weaponPreview:AddDesc(point, description)
```

&nbsp;

## `AddEmitter`

- `void` &nbsp; `weaponPreview:AddEmitter(point, emitter, duration, alwaysShow)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `point` | Point | The location on the board to display the emitter |
| `emitter` | string | The internal name for the emitter |
| `duration` | number | (Optional) The duration to display the emitter. Defaults to `infinite` |
| `alwaysShow` | boolean | (optional) Queued marks stay visible without hover. Default `false`. |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), playing an emitter on a `point` on the board.

Example:
```lua
local point = Point(0, 0) 
local emitter = "Emitter_tiles_grass" 
weaponPreview:AddEmitter(point, emitter)
```

&nbsp;

## `AddFlashing`

- `void` &nbsp; `weaponPreview:AddFlashing(point, flash, duration, alwaysShow)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `point` | Point | The location on the board to cause to flash |
| `flash` | boolean | (Optional) Whether to cause the grid icons on a tile to start flashing or not. Defaults to `true` |
| `duration` | number | (Optional) The duration to play the flashing. Defaults to `infinite` |
| `alwaysShow` | boolean | (optional) Queued marks stay visible without hover. Default `false`. |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), causing grid icons of buildings to flash on a `point` on the board.

Example:
```lua
local point = Point(0, 0) 
weaponPreview:AddFlashing(point)
```

&nbsp;

## `AddFunction`

- `void` &nbsp; `weaponPreview:AddFunction(function fn, number duration, ...)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `fn` | function | The function to execute during the preview |
| `duration` | number | (Optional) The duration for which this function mark is active. Defaults to `infinite` |
| `...` | any | (Optional) Additional arguments to pass to the function when it's called |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), allowing custom Lua code to be executed as part of the preview. The function receives the additional arguments provided after `duration`. This is useful for custom preview logic that doesn't fit into the standard mark types.

Example:
```lua
-- Add a custom function that runs during the preview
local function customPreview(pawn, weapon, ...)
    -- Custom preview logic here
    LOG("Running custom preview for " .. pawn:GetMechName())
end

weaponPreview:AddFunction(customPreview, 1.0, Pawn, "MyWeapon")
```

&nbsp;

## `AddImage`

- `void` &nbsp; `weaponPreview:AddImage(point, path, gl_color, duration, alwaysShow)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `point` | Point | The location on the board to display the image |
| `path` | string | The path to the image to display |
| `gl_color` | GL_Color | The color tint added to the image |
| `duration` | number | (Optional) The duration to display the image. Defaults to `infinite` |
| `alwaysShow` | boolean | (optional) Queued marks stay visible without hover. Default `false`. |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), displaying an image on a `point` on the board.

Example:
```lua
local point = Point(0, 0) 
local path = "img/combat/tile_icon/tile_rock.png" 
local gl_color = GL_Color(255, 255, 255, 255) 
weaponPreview:AddImage(point, path, gl_color)
```

&nbsp;

## `AddSimpleColor`

- `void` &nbsp; `weaponPreview:AddSimpleColor(point, gl_color, duration, alwaysShow)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `point` | Point | The location on the board to display the color |
| `gl_color` | GL_Color | The color to display |
| `duration` | number | (Optional) The duration to display the color. Defaults to `infinite` |
| `alwaysShow` | boolean | (optional) Queued marks stay visible without hover. Default `false`. |

&nbsp;

Adds a [mark](#mark) to the [preview](#preview), displaying a color on a `point` on the board. Simple colors can not stack.

Example:
```lua
local point = Point(0, 0) 
local gl_color = GL_Color(255, 255, 255, 255) 
weaponPreview:AddSimpleColor(point, gl_color)
```

&nbsp;

- `void` &nbsp; `WeaponPreview.ClearMarks(state)`

&nbsp;

Clears preview marks. Call with **dot**, not colon.

| Argument name | Type | Description |
|---------------|------|-------------|
| `state` | number | (optional) A `STATE_*` value. If omitted, clears all mark lists. If set, clears only that state’s marks |

Example:
```lua
WeaponPreview.ClearMarks()
WeaponPreview.ClearMarks(WeaponPreview.STATE_SKILL_EFFECT)
```

&nbsp;

## `ExecuteWithState`

- `void` &nbsp; `WeaponPreview.ExecuteWithState(state, fn, queuedPawnId)`

Temporarily sets the preview state, runs `fn`, then restores the previous state. Use this to add marks from skill build hooks/events. Call with **dot**, not colon.

| Argument name | Type | Description |
|---------------|------|-------------|
| `state` | number | `WeaponPreview.STATE_*` to set while `fn` runs |
| `fn` | function | Code that adds marks (etc.) under that state |
| `queuedPawnId` | number | **Required** when `state` is `STATE_QUEUED_SKILL` or `STATE_QUEUED_FINAL_EFFECT` (attacker pawn id for queued mark storage). Optional otherwise |

Example:
```lua
WeaponPreview.ExecuteWithState(WeaponPreview.STATE_SKILL_EFFECT, function()
    WeaponPreview:AddAnimation(loc, animKey, nil, groupId, description)
end)

WeaponPreview.ExecuteWithState(WeaponPreview.STATE_QUEUED_SKILL, function()
    WeaponPreview:AddAnimation(loc, animKey, nil, groupId, description, true)
end, attackingPawn:GetId())
```

&nbsp;

## `GetQueuedSkillEffectMarker`

- `number`, `string`, `number` &nbsp; `weaponPreview:GetQueuedSkillEffectMarker()`

&nbsp;

Returns 3 variables describing the queued weapon currently marking the board. A queued weapon will mark the board when a unit that is queueing a weapon is highlighted, and there is no armed weapon marking the board with `GetSkillEffect`. If there's currently no queued weapon marking the board, this function will return `-1, "", -1`.

| Variable name | Type | Description |
|---------------|------|-------------|
| pawnId | number | The id of the pawn marking the board |
| weapon | string | The queued weapon marking the board |
| weaponIndex | number | The weapon index of the weapon marking the board |

| Weapon Index | Description |
|--------------|-------------|
| -1 | No Weapon |
| 0 | Move |
| 1 | Primary Weapon |
| 2 | Secondary Weapon |
| 50 | Repair Skill |

Example:
```lua
LOGF("Pawn with id %q, with weapon %s in weapon index %s is currently marking the board", weaponPreview:GetQueuedSkillEffectMarker())
```

&nbsp;

## `GetQueuedFinalEffectMarker`

- `number`, `string`, `number` &nbsp; `weaponPreview:GetQueuedFinalEffectMarker()`

&nbsp;

See `GetQueuedSkillEffectMarker`. This is the same thing but for Queued Final Effects (queued second clicks)

&nbsp;

## `GetSkillEffectMarker`

- `number`, `string`, `number` &nbsp; `weaponPreview:GetSkillEffectMarker()`

&nbsp;

Returns 3 variables describing the armed weapon currently marking the board with its `GetSkillEffect`. An armed weapon will mark the board with its `GetSkillEffect` when it's armed and highlighting a valid tile as defined by its `GetTargetArea`. If there's no armed weapon currently marking the board with its `GetSkillEffect`, this function will return `-1, "", -1`.

| Variable name | Type | Description |
|---------------|------|-------------|
| pawnId | number | The id of the pawn marking the board |
| weapon | string | The armed weapon marking the board |
| weaponIndex | number | The weapon index of the weapon marking the board |

| Weapon Index | Description |
|--------------|-------------|
| -1 | No Weapon |
| 0 | Move |
| 1 | Primary Weapon |
| 2 | Secondary Weapon |
| 50 | Repair Skill |

Example:
```lua
LOGF("Pawn with id %q, with weapon %s in weapon index %s is currently marking the board", weaponPreview:GetSkillEffectMarker())
```

&nbsp;

## `GetFinalEffectMarker`

- `number`, `string`, `number` &nbsp; `weaponPreview:GetFinalEffectMarker()`

&nbsp;

Returns 3 variables describing the armed weapon currently marking the board with its `GetFinalEffect`. An armed weapon will mark the board with its `GetFinalEffect` when it's a two-click weapon and highlighting a valid tile as defined by its `GetSecondTargetArea`. If there's no armed weapon currently marking the board with its `GetFinalEffect`, this function will return `-1, "", -1`.

| Variable name | Type | Description |
|---------------|------|-------------|
| pawnId | number | The id of the pawn marking the board |
| weapon | string | The armed weapon marking the board |
| weaponIndex | number | The weapon index of the weapon marking the board |

| Weapon Index | Description |
|--------------|-------------|
| -1 | No Weapon |
| 0 | Move |
| 1 | Primary Weapon |
| 2 | Secondary Weapon |
| 50 | Repair Skill |

Example:
```lua
LOGF("Pawn with id %q, with weapon %s in weapon index %s is currently marking the board", weaponPreview:GetFinalEffectMarker())
```

&nbsp;

## `GetGroupData`

- `table|nil` &nbsp; `WeaponPreview:GetGroupData(groupId)`

Returns the internal group registration table (`offset`, `multiIcon`, `multiIconMarkData`, `groupMultiIconKey`) or nil if not registered.

See `RegisterGroup` for more details on returned table fields

&nbsp;

## `GetTargetAreaMarker`

- `number`, `string`, `number` &nbsp; `weaponPreview:GetTargetAreaMarker()`

&nbsp;

Returns 3 variables describing the armed weapon currently marking the board with its `GetTargetArea`. An armed weapon will continuously mark the board with its `GetTargetArea` whenever it's armed. If there's no armed weapon currently marking the board, this function will return `-1, "", -1`.

| Variable name | Type | Description |
|---------------|------|-------------|
| pawnId | number | The id of the pawn marking the board |
| weapon | string | The armed weapon marking the board |
| weaponIndex | number | The weapon index of the weapon marking the board |

| Weapon Index | Description |
|--------------|-------------|
| -1 | No Weapon |
| 0 | Move |
| 1 | Primary Weapon |
| 2 | Secondary Weapon |
| 50 | Repair Skill |

Example:
```lua
LOGF("Pawn with id %q, with weapon %s in weapon index %s is currently marking the board", weaponPreview:GetTargetAreaMarker())
```

&nbsp;

## `GetSecondTargetAreaMarker`

- `number`, `string`, `number` &nbsp; `weaponPreview:GetSecondTargetAreaMarker()`

&nbsp;

Returns 3 variables describing the armed weapon currently marking the board with its `GetSecondTargetArea`. An armed weapon will mark the board with its `GetSecondTargetArea` when it's a two-click weapon and the first target has been selected. If there's no armed weapon currently marking the board with its `GetSecondTargetArea`, this function will return `-1, "", -1`.

| Variable name | Type | Description |
|---------------|------|-------------|
| pawnId | number | The id of the pawn marking the board |
| weapon | string | The armed weapon marking the board |
| weaponIndex | number | The weapon index of the weapon marking the board |

| Weapon Index | Description |
|--------------|-------------|
| -1 | No Weapon |
| 0 | Move |
| 1 | Primary Weapon |
| 2 | Secondary Weapon |
| 50 | Repair Skill |

Example:
```lua
LOGF("Pawn with id %q, with weapon %s in weapon index %s is currently marking the board", weaponPreview:GetSecondTargetAreaMarker())
```

&nbsp;

## `IsQueuedSkillEffectMarker`

- `boolean` &nbsp; `weaponPreview:IsQueuedSkillEffectMarker()`

&nbsp;

Returns `true` if there is currently a queued weapon marking the board; otherwise `false`. A queued weapon will mark the board when a unit that is queueing a weapon is highlighted, and there is no armed weapon marking the board with `GetSkillEffect`.

Example:
```lua
LOGF("A queued weapon is currently marking the board: %s", weaponPreview:IsQueuedSkillEffectMarker())
```

&nbsp;

## `IsQueuedFinalEffectMarker`

- `boolean` &nbsp; `weaponPreview:IsQueuedFinalEffectMarker()`

&nbsp;

Returns `true` if there is currently a queued final effect weapon marking the board; otherwise `false`. A queued final effect weapon will mark the board when a unit that is queueing a two click weapon is highlighted, and there is no armed weapon marking the board with `GetSkillEffect`.

Example:
```lua
LOGF("A queued two click weapon is currently marking the board: %s", weaponPreview:IsQueuedFinalEffectMarker())
```

&nbsp;

## `IsSkillEffectMarker`

- `boolean` &nbsp; `weaponPreview:IsSkillEffectMarker()`

&nbsp;

Returns `true` if there's currently an armed weapon marking the board with its `GetSkillEffect`; otherwise `false`. An armed weapon will mark the board with its `GetSkillEffect` when it's armed and highlighting a valid tile as defined by its `GetTargetArea`.

Example:
```lua
LOGF("An armed weapon is currently marking the board with 'GetSkillEffect': %s", weaponPreview:IsSkillEffectMarker())
```

&nbsp;

## `IsFinalEffectMarker`

- `boolean` &nbsp; `weaponPreview:IsFinalEffectMarker()`

&nbsp;

Returns `true` if there's currently an armed weapon marking the board with its `GetFinalEffect`; otherwise `false`. An armed weapon will mark the board with its `GetFinalEffect` when it's a two-click weapon and highlighting a valid tile as defined by its `GetSecondTargetArea`.

Example:
```lua
LOGF("An armed weapon is currently marking the board with 'GetFinalEffect': %s", weaponPreview:IsFinalEffectMarker())
```

&nbsp;

## `IsTargetAreaMarker`

- `boolean` &nbsp; `weaponPreview:IsTargetAreaMarker()`

&nbsp;

Returns `true` if there's currently an armed weapon marking the board with its `GetTargetArea`; otherwise `false`. An armed weapon will continuously mark the board with its `GetTargetArea` whenever it's armed.

Example:
```lua
LOGF("An armed weapon is currently marking the board with 'GetTargetArea': %s", weaponPreview:IsTargetAreaMarker())
```

&nbsp;

## `IsSecondTargetAreaMarker`

- `boolean` &nbsp; `weaponPreview:IsSecondTargetAreaMarker()`

&nbsp;

Returns `true` if there's currently an armed weapon marking the board with its `GetSecondTargetArea`; otherwise `false`. An armed weapon will mark the board with its `GetSecondTargetArea` when it's a two-click weapon and the first target has been selected.

Example:
```lua
LOGF("An armed weapon is currently marking the board with 'GetSecondTargetArea': %s", weaponPreview:IsSecondTargetAreaMarker())
```

&nbsp;

## `RegisterGroup`

- `void` &nbsp; `weaponPreview:RegisterGroup(groupId, offset, multiIcon, multiIconMarkData)`

| Argument | Type | Description |
|----------|------|-------------|
| `groupId` | string | Unique group name (e.g. mod id + purpose) |
| `offset` | Point | PosX/PosY applied to all animations in this group |
| `multiIcon` | string | (optional) ANIMS key for consolidated multi-icon; defaults to library `DEFAULT_MULTI_ICON` |
| `multiIconMarkData` | table | (optional) `{duration, delay, loop}` for multi-icon mark |

Registers a group of icons which are functionally or logically related that when multiple should be shown instead a multi-icon will be displayed and
will combine the individual tooltips of the icons for the multi-icon.

Call once during mod `load()` before previewing grouped animations. Safe to call only once per `groupId` (subsequent calls are ignored).

Example:
```lua
WeaponPreview:RegisterGroup("more_plus_levelup_skills", Point(-25, 11))
```

&nbsp;

## `ResetQueuedSkillEffectTimer`

- `void` &nbsp; `weaponPreview:ResetQueuedSkillEffectTimer()`

&nbsp;

Resets the timer used to keep track of which [mark](#mark) to play during a [preview](#preview) of a queued weapon's `GetQueuedSkillEffect`.

Example:
```lua
weaponPreview:ResetQueuedSkillEffectTimer()
```

&nbsp;

## `ResetQueuedFinalEffectTimer`

- `void` &nbsp; `weaponPreview:ResetQueuedFinalEffectTimer()`

&nbsp;

Resets the timer used to keep track of which [mark](#mark) to play during a [preview](#preview) of a queued weapon's `GetQueuedFinalEffect`.

Example:
```lua
weaponPreview:ResetQueuedFinalEffectTimer()
```

&nbsp;

## `ResetSkillEffectTimer`

- `void` &nbsp; `weaponPreview:ResetSkillEffectTimer()`

&nbsp;

Resets the timer used to keep track of which [mark](#mark) to play during a [preview](#preview) of an armed weapon's `GetSkillEffect`. Can for instance be used in the beginning of `GetSkillEffect` to force a [preview](#preview) to always start from the beginning when targetting a new tile.

Example:
```lua
weaponPreview:ResetSkillEffectTimer()
```

&nbsp;

## `ResetFinalEffectTimer`

- `void` &nbsp; `weaponPreview:ResetFinalEffectTimer()`

&nbsp;

Resets the timer used to keep track of which [mark](#mark) to play during a [preview](#preview) of an armed weapon's `GetFinalEffect`. Can for instance be used in the beginning of `GetFinalEffect` to force a [preview](#preview) to always start from the beginning when targetting the second tile of a two-click weapon.

Example:
```lua
weaponPreview:ResetFinalEffectTimer()
```

&nbsp;

## `ResetTargetAreaTimer`

- `void` &nbsp; `weaponPreview:ResetTargetAreaTimer()`

&nbsp;

Resets the timer used to keep track of which [mark](#mark) to play during a [preview](#preview) of an armed weapon's `GetTargetArea`.

Example:
```lua
weaponPreview:ResetTargetAreaTimer()
```

&nbsp;

## `ResetSecondTargetAreaTimer`

- `void` &nbsp; `weaponPreview:ResetSecondTargetAreaTimer()`

&nbsp;

Resets the timer used to keep track of which [mark](#mark) to play during a [preview](#preview) of an armed weapon's `GetSecondTargetArea`. Can be used to force the second target area preview to restart from the beginning.

Example:
```lua
weaponPreview:ResetSecondTargetAreaTimer()
```

&nbsp;

## `SetLooping`

- `void` &nbsp; `weaponPreview:SetLooping(loop)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `loop` | boolean | Whether to enable or disable looping. Defaults to `true` |

&nbsp;

Disables looping if `false`. Otherwise enables looping.

Example:
```lua
weaponPreview:SetLooping(false)
```

&nbsp;

# Constants

The following constants represent different preview states and can be used with `ExecuteWithState`.

| Constant | Value |
|----------|------:|
| `STATE_NONE` | `0` |
| `STATE_SKILL_EFFECT` | `1` |
| `STATE_TARGET_AREA` | `2` |
| `STATE_QUEUED_SKILL` | `3` |
| `STATE_SECOND_TARGET_AREA` | `4` |
| `STATE_FINAL_EFFECT` | `5` |
| `STATE_QUEUED_FINAL_EFFECT` | `6` |

&nbsp;

## `STATE_NONE`

- `number` &nbsp; `weaponPreview.STATE_NONE`

&nbsp;

Represents the idle state when no weapon preview is currently active. This is the default state when no weapon is selected or being previewed.

Example:
```lua
-- Check if we're in the idle state
if currentState == weaponPreview.STATE_NONE then
    -- No preview active
end
```

&nbsp;

## `STATE_SKILL_EFFECT`

- `number` &nbsp; `weaponPreview.STATE_SKILL_EFFECT`

&nbsp;

Represents the state when a weapon's `GetSkillEffect` is being previewed. This state is active when a weapon is armed and hovering over a valid target tile.

Example:
```lua
-- Execute code in skill effect preview context
weaponPreview:ExecuteWithState(weaponPreview.STATE_SKILL_EFFECT, function()
    -- This runs during skill effect preview
end)
```

&nbsp;

## `STATE_TARGET_AREA`

- `number` &nbsp; `weaponPreview.STATE_TARGET_AREA`

&nbsp;

Active while an armed weapon continuously previews `GetTargetArea`.

&nbsp;

## `STATE_QUEUED_SKILL`

- `number` &nbsp; `weaponPreview.STATE_QUEUED_SKILL`

&nbsp;

Represents the state when a queued weapon's skill effect is being previewed. This state is active when hovering over a unit that has a weapon queued for the next turn, and no armed weapon is currently active.

Example:
```lua
-- Check if we're previewing a queued skill
if currentState == weaponPreview.STATE_QUEUED_SKILL then
    -- Queued weapon preview is active
end
```

&nbsp;

## `STATE_SECOND_TARGET_AREA`

- `number` &nbsp; `weaponPreview.STATE_SECOND_TARGET_AREA`

&nbsp;

Represents the state when a two-click weapon's `GetSecondTargetArea` is being previewed. This state is active when a two-click weapon is armed after the first click and displaying the available second target locations.

Example:
```lua
-- Execute code in second target area preview context
weaponPreview:ExecuteWithState(weaponPreview.STATE_SECOND_TARGET_AREA, function()
    -- This runs during second target area preview
end)
```

&nbsp;

## `STATE_FINAL_EFFECT`

- `number` &nbsp; `weaponPreview.STATE_FINAL_EFFECT`

&nbsp;

Represents the state when a two-click weapon's `GetFinalEffect` is being previewed. This state is active when a two-click weapon is armed and hovering over a valid second target tile

Example:
```lua
-- Execute code in final effect preview context
weaponPreview:ExecuteWithState(weaponPreview.STATE_FINAL_EFFECT, function()
    -- This runs during final effect preview of two-click weapons
end)
```

&nbsp;

## `STATE_QUEUED_FINAL_EFFECT`

- `number` &nbsp; `weaponPreview.STATE_QUEUED_FINAL_EFFECT`

&nbsp;

Active while previewing a **queued** pawn's `GetFinalEffect` (two-click weapons).

&nbsp;


## `DEFAULT_MULTI_ICON`

- `string` &nbsp; `weaponPreview.DEFAULT_MULTI_ICON` (`"weaponPreview_icon_multihit"`)

&nbsp;

Default animation key used when consolidating multiple grouped icons on one tile. Groups may override via `RegisterGroup`'s `multiIcon` argument.

&nbsp;

# events

The following events can be subscribed to, in order to be informed when the current marker changes.

Documentation on how to use events: [Event System](https://github.com/kartoFlane/ITB-ModLoader/wiki/Event-system)

&nbsp;

## `onQueuedSkillEffectHidden`

- `void` &nbsp; `onQueuedSkillEffectHidden:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn queueing the weapon |
| `weapon` | string | The weapon being queued |
| `weaponIndex` | number | The weapon index of the weapon being queued |

&nbsp;

Dispatched when a queued weapon stops marking the board. A queued weapon will mark the board when a unit that is queueing a weapon is highlighted, and there is no armed weapon marking the board with `GetSkillEffect`.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s stopped marking with "..
		"its queued weapon %q with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onQueuedSkillEffectHidden:subscribe(handler)
```

&nbsp;

## `onQueuedSkillEffectShown`

- `void` &nbsp; `onQueuedSkillEffectShown:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn queueing the weapon |
| `weapon` | string | The weapon being queued |
| `weaponIndex` | number | The weapon index of the weapon being queued |

&nbsp;

Dispatched when a queued weapon begins marking the board. A queued weapon will mark the board when a unit that is queueing a weapon is highlighted, and there is no armed weapon marking the board with `GetSkillEffect`.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s started marking with "..
		"its queued weapon %q with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onQueuedSkillEffectShown:subscribe(handler)
```

&nbsp;

## `onQueuedFinalEffectHidden`

- `void` &nbsp; `onQueuedFinalEffectHidden:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn queueing the weapon |
| `weapon` | string | The weapon being queued |
| `weaponIndex` | number | The weapon index of the weapon being queued |

&nbsp;

Dispatched when a queued weapon stops marking the board. A queued weapon will mark the board when a unit that is queueing a two click weapon is highlighted, and there is no armed weapon marking the board with `GetSkillEffect`.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s stopped marking with "..
		"its queued two click weapon %q with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onQueuedFinalEffectHidden:subscribe(handler)
```

&nbsp;

## `onQueuedFinalEffectShown`

- `void` &nbsp; `onQueuedFinalEffectShown:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn queueing the weapon |
| `weapon` | string | The weapon being queued |
| `weaponIndex` | number | The weapon index of the weapon being queued |

&nbsp;

Dispatched when a queued two click weapon begins marking the board. A queued two click weapon will mark the board when a unit that is queueing a weapon is highlighted, and there is no armed weapon marking the board with `GetSkillEffect`.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s started marking with "..
		"its queued two click weapon %q with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onQueuedFinalEffectShown:subscribe(handler)
```

&nbsp;

## `onSkillEffectHidden`

- `void` &nbsp; `onSkillEffectHidden:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn arming the weapon |
| `weapon` | string | The weapon being armed |
| `weaponIndex` | number | The weapon index of the weapon being armed |

&nbsp;

Dispatched when an armed weapon stops marking the board with its `GetSkillEffect`. An armed weapon will mark the board with its `GetSkillEffect` when it's armed and highlighting a valid tile as defined by its `GetTargetArea`.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s stopped marking with "..
		"GetSkillEffect with its armed weapon %q "..
		"with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onSkillEffectHidden:subscribe(handler)
```

&nbsp;

## `onSkillEffectShown`

- `void` &nbsp; `onSkillEffectShown:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn arming the weapon |
| `weapon` | string | The weapon being armed |
| `weaponIndex` | number | The weapon index of the weapon being armed |

&nbsp;

Dispatched when an armed weapon begins marking the board with its `GetSkillEffect`. An armed weapon will mark the board with its `GetSkillEffect` when it's armed and highlighting a valid tile as defined by its `GetTargetArea`.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s started marking with "..
		"GetSkillEffect with its armed weapon %q "..
		"with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onSkillEffectShown:subscribe(handler)
```

&nbsp;

## `onFinalEffectHidden`

- `void` &nbsp; `onFinalEffectHidden:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn arming the weapon |
| `weapon` | string | The weapon being armed |
| `weaponIndex` | number | The weapon index of the weapon being armed |

&nbsp;

Dispatched when an armed weapon stops marking the board with its `GetFinalEffect`. An armed weapon will mark the board with its `GetFinalEffect` when it's a two-click weapon and highlighting a valid tile as defined by its `GetSecondTargetArea`.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s stopped marking with "..
		"GetFinalEffect with its armed weapon %q "..
		"with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onFinalEffectHidden:subscribe(handler)
```

&nbsp;

## `onFinalEffectShown`

- `void` &nbsp; `onFinalEffectShown:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn arming the weapon |
| `weapon` | string | The weapon being armed |
| `weaponIndex` | number | The weapon index of the weapon being armed |

&nbsp;

Dispatched when an armed weapon begins marking the board with its `GetFinalEffect`. An armed weapon will mark the board with its `GetFinalEffect` when it's a two-click weapon and highlighting a valid tile as defined by its `GetSecondTargetArea`.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s started marking with "..
		"GetFinalEffect with its armed weapon %q "..
		"with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onFinalEffectShown:subscribe(handler)
```

&nbsp;

## `onTargetAreaHidden`

- `void` &nbsp; `onTargetAreaHidden:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn arming the weapon |
| `weapon` | string | The weapon being armed |
| `weaponIndex` | number | The weapon index of the weapon being armed |

&nbsp;

Dispatched when an armed weapon stops marking the board with its `GetTargetArea`. An armed weapon will continuously mark the board with its `GetTargetArea` whenever it's armed.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s stopped marking with "..
		"GetTargetArea with its armed weapon %q "..
		"with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onTargetAreaHidden:subscribe(handler)
```

&nbsp;

## `onTargetAreaShown`

- `void` &nbsp; `onTargetAreaShown:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn arming the weapon |
| `weapon` | string | The weapon being armed |
| `weaponIndex` | number | The weapon index of the weapon being armed |

&nbsp;

Dispatched when an armed weapon starts marking the board with its `GetTargetArea`. An armed weapon will continuously mark the board with its `GetTargetArea` whenever it's armed.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s started marking with "..
		"GetTargetArea with its armed weapon %q "..
		"with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onTargetAreaShown:subscribe(handler)
```

&nbsp;

## `onSecondTargetAreaHidden`

- `void` &nbsp; `onSecondTargetAreaHidden:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn arming the weapon |
| `weapon` | string | The weapon being armed |
| `weaponIndex` | number | The weapon index of the weapon being armed |

&nbsp;

Dispatched when an armed weapon stops marking the board with its `GetSecondTargetArea`. An armed weapon will mark the board with its `GetSecondTargetArea` when it's a two-click weapon and the first target has been selected.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s stopped marking with "..
		"GetSecondTargetArea with its armed weapon %q "..
		"with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onSecondTargetAreaHidden:subscribe(handler)
```

&nbsp;

## `onSecondTargetAreaShown`

- `void` &nbsp; `onSecondTargetAreaShown:subscribe(eventHandler)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnId` | number | The id of the pawn arming the weapon |
| `weapon` | string | The weapon being armed |
| `weaponIndex` | number | The weapon index of the weapon being armed |

&nbsp;

Dispatched when an armed weapon starts marking the board with its `GetSecondTargetArea`. An armed weapon will mark the board with its `GetSecondTargetArea` when it's a two-click weapon and the first target has been selected.

Example:
```lua
local handler = function(pawnId, weapon, weaponIndex)
	LOGF(
		"Pawn with pawnId %s started marking with "..
		"GetSecondTargetArea with its armed weapon %q "..
		"with weapon index %s",
		pawnId,
		weapon,
		weaponIndex
	)
end

weaponPreview.events.onSecondTargetAreaShown:subscribe(handler)
```

&nbsp;