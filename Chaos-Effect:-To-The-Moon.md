To The Moon is a Timed Chaos Effect. It lasts anywhere from 20 to 150 ticks.

## Effects
In versions 1.2 and below, the player accelerates upwards at *e* units per tick, per tick. *e* is Euler's number, which is ~2.71.

Starting in version 1.3, the player now accelerates upwards at *e*/2 units per tick, per tick. The player stops accelerating if their speed is greater than 10*e* or if their y position is greater than 500.

## Applicability
To the Moon is always applicable in versions below 1.3. As of version 1.3, To the Moon is only applicable if the player's y position is below 500.

## Exclusivity
To The Moon is mutually exclusive with [Smack Down](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Smack-Down) and [Shakeweight](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Shakeweight).

## History
|Version|Notes|
|:-----:|:----|
|1.0    |Introduced|
|1.2    |Now mutually exclusive with Smack Down and Shakeweight|
|1.3    |Acceleration reduced to half, now stops accelerating if the player is too fast or too high|