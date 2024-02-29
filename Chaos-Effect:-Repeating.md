Repeating is an Interval Triggered Chaos Effect. It lasts exactly 1000 ticks, activates once every 10 to 60 ticks, and can be triggered anywhere from 3 to 5 times.

## Effect
Repeating's effect is to trigger and apply one Instant Chaos Effect every activation interval, though not all Instant Chaos Effects can be applied this way. In particular, only the following Instant Chaos Effects are valid targets for Repeating:
- [Double Trouble](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Double-Trouble)
- [Ghast](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Ghast)
- [Glint](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Glint)
- [Infestation](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Infestation)
- [Oof](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Oof)
- [Reorganize](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Reorganize)
- [Sound](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Sound) 
- [SuperFish!](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-SuperFish!)
- [Switcheroo](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Switcheroo)
- [Twitch](https://github.com/yeelp/MCCE/wiki/Chaos-Effect:-Twitch)

Whichever effect Repeating picks will be the effect it applies every activation interval until it has consumed all of its triggers. Repeating will not check if the Instant Chaos Effect is applicable or not, it will just attempt to apply it anyway. Repeating will consume all of its activation triggers within at most 300 ticks, meaning for the last 600 ticks it will be active but do nothing.

## Applicability
Repeating is always applicable.

## Exclusivity
Repeating is not mutually exclusive with any other Chaos Effect.

## History
|Version|Notes|
|:-----:|:----|
|1.1    |Introduced|