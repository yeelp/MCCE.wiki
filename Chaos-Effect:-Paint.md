Paint is am Optional Timed Chaos Effect. It lasts anywhere from 1200 to 2400 ticks.

## Effects
Paint prevents the game from clearing the frame buffer every frame, preventing the screen from updating. This creates a painting effect where each previous frame is drawn on top of each other. The frame buffer is cleared once every 800 ticks.

Paint sometimes causes items in the hotbar and inventory to stop rendering. The items may eventually render again, but isn't guaranteed when the effect ends. The only way to make the items render again is to restart the game. 

## Applicability
Paint is applicable if [Rainbow](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Rainbow) is not active. If Paint is active, Rainbow can still be applied.

## Exclusivity
Paint is mutually exclusive with [Mob Vision](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Mob-Vision), [Colour Inversion](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Colour-Inversion) and [Bake](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Bake).

## Enabling
In the config file under the `game` section is the option `paint`. It is default to `false`. Setting it to `true` allows Paint to be applied in game. If disabled, it can still be applied through the [Chaos Command](https://github.com/yeelp/MCCE/wiki/Chaos-Command) if its name is used as the argument.

## History
|Version|Notes|
|:-----:|:---:|
|1.3    |Introduced|