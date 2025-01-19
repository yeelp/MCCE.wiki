Block Rain is a Timed Chaos Effect. It lasts anywhere from 1200 to 2400 ticks when applied. It was Optional in version 1.1.

## Effect
When applied, Block Rain will cause a random block to fall from the sky every tick. Only non portal blocks can fall from the sky (though End Gateways are exempt from this). The block will spawn at the build limit and will be spawn no further than 15 blocks away from the player horizontally. While mostly any block is possible, including snapshot blocks that are disabled, there are some caveats to some blocks:
- blocks with containers will always be empty.
- Cauldrons can be filled with any of their possible liquids.
- Only the bottom half of Beds and Doors will appear.
- The falling blocks will drop no item if it falls on something like a torch.

## Applicability
Block Rain can not be the first effect applied to a player when they spawn into the world for the first time.

Block Rain is only applicable if the player's current position is exposed to the sky. Afterwards, it doesn't matter where the player is, the player mus just be exposed to the sky for Block Rain to apply. However, even if these conditions are met, there is a 25% chance that Block Rain can't be selected.

## Exclusivity
Block Rain is not exclusive with any other Chaos Effect.

## Enabling
In the config file under the `game` section is the option `blockrain`. It is default to false (defaults to true in 1.2+). Setting it to `true` allows Block Rain to be applied in game. If disabled, it can still be applied through the [Chaos Command](https://github.com/yeelp/MCCE/wiki/Chaos-Command) if its name is used as the argument.

## History
|Version|Notes|
|:-----:|:----|
|1.1    |Introduced|
|1.2    |Effect is no longer an Optional effect. It also can not be the first effect.|