# Emitter

![Emitter block](assets/images/emitter.jpg)

The Emitter block acts like a Pixelmon spawner, spawning a pokemon around every 10 seconds. It uses [Lures](https://pixelmonmod.com/wiki/Lures) as fuel, which last for one minute. 

Spawning a pokemon will fail when there are no valid blocks nearby, or if the attempted spawn is a Legendary, Mythical, or Ultra Beast.

Every Emitter can spawn up to 5 pokemon of the same type of the Lure. All pokemon spawn at lvl 1, and have random IVs/natures/movesets. If the Emitter is destroyed, any wild pokemon it has spawned will automatically despawn.