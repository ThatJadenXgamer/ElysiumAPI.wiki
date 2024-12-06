Use-Behaviors are data-driven registries which fire when a block has been right-clicked
it allows you to easily add new interaction functionality to any block and have it do custom behaviors afterwards

> [!NOTE]
> doing /reload does not work as it's a datapack-registry and requires relogging into a world

use-behaviors are stored inside `data/<namespace>/elysium/block/use-behaviors` as jsons and get loaded when the world starts

here's an example use-behavior which makes it so flowers can be duplicated with bone-meal similar to bedrock edition
```json
{
  "blocks": "#minecraft:small_flowers",
  "item_condition": "minecraft:bone_meal",
  "chance_to_fail": 2,
  "behaviors": {
    "type": "place_itself",
    "pos": "random_horizontal",
    "pos_offset": 0,
    "after_use_item": "consume",
    "can_replace_solids": false,
    "particles": {
      "particle_type": "minecraft:happy_villager",
      "x_velocity": 0.0,
      "y_velocity": 0.0,
      "z_velocity": 0.0
    },
    "sounds": {
      "sound_event": "minecraft:item.bone_meal.use",
      "volume": 1.0,
      "pitch": 1.0
    }
  }
}
```

| Variable | Description | Takes In | Required |
| --- | --- | --- | --- |
| blocks | This use-behavior will work for all blocks defined here | Tags, Single Block-ids or an Array of Block-ids | **required** |
| item_condition | only fires if you're holding this item when interacting with it | Tags, Single Block-ids or an Array of Block-ids | **required**
| chance_to_fail | odds for this use-behavior to fail, higher values fail more often | Integer | _optional_

### behaviors
> [!WARNING]
> types `drop` `drop_itself` and `insert_stack` are currently bugged and don't work 

| Variable | Description | Takes In | Required |
| --- | --- | --- | --- |
| type | defines what should happen when the use-behavior is triggered, the `itself` types place or drop themselves and don't require additional variables | `place` `place_itself` `drop` `drop_itself` `feature` | **required**
| blockstate | defines what blockstate should be placed if type is set to `place` | `Name` parameter as well as an optional `Properties` to define the blockstates for it | _optional*_
| item | defines what item gets dropped or inserted if type is set to `drop` or `insert_stack` | `Item-ids` | _optional*_
| feature | defines what configured feature gets placed if type is set to `feature` | Configured Feature Location | _optional*_
| after_use_item | defines what happens to the item in hand once the use-behavior is done, none is default | `none` `damage` `consume` | _optional_
| pos | the position where behaviors get triggered | `noop` `above` `below` `north` `east` `south` `west` `random_horizontal` | _optional_ |
| pos_offset | offsets the position by a defined number of blocks in the direction specified in `pos` | Integer | _optional_ |
| can_replace_solids | normally the use-behavior would fail if the block in `pos` is not replaceable but this overrides that | Boolean | _optional_ |

### particles (optional)
> [!WARNING]
> particles are currently bugged and do not render on client

| Variable | Description | Takes In | Required |
| --- | --- | --- | --- |
| particle_type | spawns the defined particle type | ParticleType-id | **required** |
| x_velocity | defines the X-axis velocity of the spawned particle | Double | _optional_ |
| y_velocity | defines the Y-axis velocity of the spawned particle | Double | _optional_ |
| z_velocity | defines the Z-axis velocity of the spawned particle | Double | _optional_ |


### sounds (optional)
| Variable | Description | Takes In | Required |
| --- | --- | --- | --- |
| sound_event | plays a sound when the use-behavior is fired | SoundEvent | **required** |
| volume | controls the volume of played sound | Float | _optional_ |
| pitch | controls the pitch of played sound | Float | _optional_ |

## Future Plans

> [!IMPORTANT]
> everything you see down here is subject to change!

`"blockstate_condition"` - allows people to detect certain blockstates and fire use-behaviors

`"player_conditions"` - check for various player-conditions like `is_sprinting` or `is_sneaking` to fire use-behaviors

`"component_condition"` - check for the `item_condition`'s components to fire use-behaviors

`"type": "falling_block"` - lets you add a falling block upon interaction and give it a custom trajectory