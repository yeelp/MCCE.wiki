The following diagram outlines the internal structure of Chaos Effects. Square dark blue boxes represent a hierarchy category (it's merely a classification) rounded light blue boxes represent types of Chaos Effects within that specified category.

(Note: this diagram is a high level overview and not an actual class diagram of how the Chaos Effects are implemented)

![](https://raw.githubusercontent.com/yeelp/MCCE/1.20.4/docs/images/chaosstructure.png)

Ignoring the "Chaos Effect" root category, there are two base types of Chaos Effects: Lasting Chaos Effects and Instant Chaos Effects.

## Instant Chaos Effects

Instant Chaos Effects are Chaos Effects that occur instantly when applied. Examples include: Twitch, Wither and Infestation.

#### Multi Chaos Effects

Multi Chaos Effects are a *special subtype* of Instant Chaos Effects. Multi Chaos Effects don't have a unique effect. Instead, their "effect" is to apply multiple other Chaos Effects **of any type** simultaneously.

## Lasting Chaos Effects

Lasting Chaos Effects are Chaos Effects with a duration. These Chaos Effects may have an effect that is constantly applied or active for the full duration, or has an effect that occurs a few times during the duration. There a four main types of Lasting Chaos Effects.

#### Timed Chaos Effects

Timed Chaos Effects are the simplest and most diverse type of Lasting Chaos Effects. They have a single effect that is constantly applied for the duration. The single effect may only be applicable in certain contexts (such as Item Evaporation) but the effect is always "on" for the full duration. Examples include Stick it to Them, Item Evaporation, Bouncy, Rainbow and many many more.

#### Attribute Chaos Effects

Attribute Chaos Effects are a small type of Lasting Chaos Effects. They work by altering a player attribute for the duration. They may consistently alter the attribute for the full duration or alter it at the beginning and keep it altered for the duration.

#### Triggered Chaos Effects 

Triggered Chaos Effects are another small type of Lasting Chaos Effects. They have a set amount of times they can activate during the duration. After they've "activated" or "triggered" that set number of times, it won't activate any more for the duration and the effect duration must naturally expire before it can be applied again.

#### Interval Chaos Effects
Introduced in 1.1, Interval Chaos Effects are a small type of Lasting Chaos Effects. They have an effect that periodically activates. The time it takes for it to activate again is called the activation interval. Some Interval Chaos Effects have a fixed activation interval, whereas others have activation intervals that change in length every activation.

#### Interval Triggered Chaos Effects
Also introduced in 1.1, Interval Triggered Chaos Effects are similar to both Interval Chaos Effects and Triggered Chaos Effects; That have a certain number of times they can activate and may activate once every activation interval.