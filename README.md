# ElementWeapon

![Unreal Engine 5.7](https://img.shields.io/badge/Unreal_Engine-5.7-313131?logo=unrealengine&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white)

Personal project, unfinished.

An FPS gun built from three parts: trigger, barrel and muzzle. Elements slot into any of them, and each part takes something different from the element. The trigger sets the fire mode and what happens on impact, the barrel decides how the shot travels, and the muzzle decides what the hit does to the target. The parts never call each other, so any element works in any slot and a new combination needs no extra code. I made it for my portfolio, and everything runs in a test level.

<p align="center">
  <img src="Docs/media/elementweapon-spread.gif" width="720" alt="A barrel element fires a fan of hitscan shots; green lines hit enemies and damage numbers pop up.">
</p>

## What you're seeing

| Piercing hitscan | Explosive impact |
|---|---|
| <img src="Docs/media/elementweapon-pierce.gif" width="100%" alt="A hitscan shot goes through several enemies in a row. Green marks a hit, blue marks the wall where it stops."> | <img src="Docs/media/elementweapon-explosion.gif" width="100%" alt="Shots explode on impact; red debug spheres show the blast radius and every enemy inside takes damage."> |
| The ray keeps going through enemies until it reaches its pierce limit. Green is an enemy hit, blue is a wall and red is a miss. | The impact checks who is inside the blast radius, and the muzzle's effect lands on all of them. |

| Stream | |
|---|---|
| <img src="Docs/media/elementweapon-stream.gif" width="100%" alt="A continuous stream: an orange debug box shows the swept volume and green spheres mark each enemy it hits."> | The stream sweeps a sphere along the aim line and can hit several targets in one pass. The orange box draws the swept volume. |

## How it's put together

[`AWeaponBase`](Source/ElementWeapon/Weapon/Standard/WeaponBase.cpp) is a container with three slots. `EquipComponent` destroys the component in a slot and creates the new one at runtime. There is one gun class, and the parts you plug into it decide how it behaves.

An element is a [`UElementalDataAsset`](Source/ElementWeapon/Elemental/ElementalDataAsset.h) with one action per part: fire mode, impact, barrel and muzzle. Each action is a small `UObject` subclass that a designer picks in the editor. Adding a behaviour means writing one new subclass; the weapon code stays as it is. The weapon passes the shot from one part to the next, which is why the parts don't need to know about each other.

[`UWeaponBarrelComponent`](Source/ElementWeapon/Weapon/Components/WeaponBarrelComponent.cpp) delivers the shot in one of three ways: a projectile, a hitscan that pierces, or a stream. Barrel elements can also split a shot into a random spread or an even fan. To aim, it traces from the camera to find what's under the crosshair, then fires from the muzzle socket towards that point.

[`UStatusComponent`](Source/ElementWeapon/Weapon/Standard/StatusComponent.cpp) keeps the active effects on a target, each with its own duration and tick interval. Hitting a target that already has the effect adds a stack. Burn deals more damage per stack. Freeze slows the target, and at five stacks it can't move.

[`ADamageNumberActor`](Source/ElementWeapon/Hud/DamageNumberActor.cpp) doesn't tick. A projectile movement component throws it upwards, its lifespan removes it, and its size depends on the damage and on how far it is from the camera.

## Where to start reading

1. [`WeaponBase.cpp`](Source/ElementWeapon/Weapon/Standard/WeaponBase.cpp): swapping parts, and how an impact reaches its targets.
2. [`WeaponBarrelComponent.cpp`](Source/ElementWeapon/Weapon/Components/WeaponBarrelComponent.cpp): aiming and the three kinds of shot.
3. [`StatusComponent.cpp`](Source/ElementWeapon/Weapon/Standard/StatusComponent.cpp), then the effects in [`Modifiers/Muzzle`](Source/ElementWeapon/Elemental/Modifiers/Muzzle).

## Status

The systems above work in the test level. The enemies are training dummies that stand still, and there are no menus or final art. Code comments are in Spanish.

## Credits

The level, the characters and the input setup come from Unreal Engine's First Person template. The ray gun model is from Sketchfab. `Plugins/VisualStudioTools` is Microsoft's Visual Studio plugin.

Javier Escutia · [Portfolio](https://eskiury.github.io) · [LinkedIn](https://www.linkedin.com/in/javierescutia/)
