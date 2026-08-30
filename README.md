# Modular Elemental Weapon Framework in Unreal Engine 5

<p align="center">
  <img src="https://img.shields.io/badge/Unreal%20Engine-5.7-blue.svg?style=for-the-badge&logo=unrealengine" alt="Unreal Engine 5">
  <img src="https://img.shields.io/badge/C%2B%2B-C%2B%2B17%20%2F%20C%2B%2B20-orange.svg?style=for-the-badge&logo=c%2B%2B" alt="Modern C++">
  <img src="https://img.shields.io/badge/Architecture-Strategy%20%26%20Composition-red.svg?style=for-the-badge" alt="Architecture">
  <img src="https://img.shields.io/badge/Design-Data--Driven-green.svg?style=for-the-badge" alt="Data-Driven Design">
</p>

## 🕹️ Overview
This project is a high-performance, fully modular **FPS combat and ballistics testing ground developed in Unreal Engine 5**. Built completely from the ground up using native **C++ (C++17/C++20)** and an architectural focus on **Composition over Inheritance**, the framework eliminates rigid weapon hierarchies. Instead of subclassing individual guns, weapons operate as generic modular actor containers assembled at runtime, driven by the **Strategy Pattern**, polymorphic data-driven actions, and two-phase geometric parallax convergence.

---

## 📸 Systems Debugging & Media

To validate dynamic projectile simulation, hitscan piercing loops, and spatial text projections, visual diagnostic tools were embedded directly into the viewport execution:

| 🎯 Iterative Piercing Traces (C++) | ⚡ Volumetric Continuous Stream Detection |
|---|---|
| Color-coded raycast debugger: Green indicates pierced targets, Blue flags world geometry termination, and Red tracks trace misses. | Conical sweep testing using sequential `SweepSingleByChannel` spheres enclosed in real-time 3D debug frustum meshes. |
| <img src="https://placehold.co/600x340/1a1a1a/00ff88?text=Piercing+Hitscan+Debugger+(C%2B%2B)" width="100%" alt="Piercing Hitscan Traces" /> | <img src="https://placehold.co/600x340/1a1a1a/ff8800?text=Stream+Volumetric+Sweep+Debugger" width="100%" alt="Stream Volumetric Sweep Debugger" /> |

### 🧩 Runtime Modular Injection & World Pickups
Technical demonstration of dynamic slot mutation (`EWeaponPartSlot`). Touching world pickups (`AElementalPickup`) transfers element attributes directly into the container using decoupled Unreal Interfaces, updating HUD prompts in real time without hard references.

<p align="center">
  <img src="https://placehold.co/850x380/1a1a1a/3399ff?text=Elemental+Pickup+Overlap+%26+Dynamic+Slot+Equip" width="85%" alt="Modular Slot Injection" />
</p>

---

## 🧠 Architectural Highlights

### 1. Composition over Inheritance (`AWeaponBase`)
Traditional game architecture often falls into the trap of class explosion (`Shotgun`, `Rifle`, `IceShotgun`, `PiercingFireRifle`). This framework solves that by decoupling weapons into atomic runtime components:
*   **Modular Container Actor (`AWeaponBase`):** A generic weapon chassis equipped with typed slots (`EWeaponPartSlot`) that dynamically receives injected components.
*   **Decoupled Modules:**
    *   `UWeaponTriggerComponent`: Encapsulates fire rates, burst counts, input buffering, and fire-mode switching.
    *   `UWeaponBarrelComponent`: Controls firing transforms, ballistic convergence math, and delivery profiles.
    *   `UWeaponMuzzleComponent`: Controls visual sockets, cosmetic offsets, and trajectory origins.
*   **The Strategy Pattern:** Firing logic and impact responses are polymorphic action objects (`UElementalAction_Barrel`, `UElementalAction_Impact`) instantiated from external `UPrimaryDataAsset` instances, making weapon behaviors interchangeable on the fly.

### 2. FPS Parallax & Ballistic Convergence Algorithm
To resolve the classic first-person perspective discrepancy—where bullets visually originate from the offset muzzle socket but must accurately hit the screen center crosshair—a two-phase convergence equation was implemented in `UWeaponBarrelComponent::GetShootTransform`:

1. Cast a forward ray from `APlayerCameraManager` out to maximum engagement range ($100\text{ m}$) to acquire the world target point $\vec{P}_{\text{target}}$:
   $$\vec{P}_{\text{target}} = \vec{P}_{\text{camera}} + (\vec{v}_{\text{camera\_forward}} \cdot 10000)$$
2. Query the actual world space transform of the socket (`MuzzleSocket`) on the weapon mesh: $\vec{P}_{\text{muzzle}}$.
3. Compute the normalized aim directional vector $\vec{v}_{\text{aim}}$:
   $$\vec{v}_{\text{aim}} = \frac{\vec{P}_{\text{target}} - \vec{P}_{\text{muzzle}}}{\Vert{}\vec{P}_{\text{target}} - \vec{P}_{\text{muzzle}}\Vert{}}$$
4. Convert the normalized directional vector into the launch rotation matrix:
   $$\text{Rot}_{\text{launch}} = \vec{v}_{\text{aim}}.\text{Rotation}()$$

### 3. Multi-Mode Ballistic Delivery Pipelines
The barrel handles three fundamentally distinct ballistic profiles:
*   **Physical Ballistic Projectiles (`ExecuteProjectileShot`):** Spawns `AWeaponProjectile` using convergence transforms, subject to gravity and aerodynamic curves handled by `UProjectileMovementComponent`.
*   **Iterative Piercing Hitscan (`ExecuteHitsCanShot`):** A custom `while` raycast traversal loop governed by `MaxPierceCount`. Employs `FCollisionQueryParams` to dynamically ignore hit actors sequentially, logging penetration counters while preventing self-collisions.
*   **Continuous Volumetric Stream (`ExecuteStreamShot`):** Dispatches overlapping spherical sweeps (`SweepSingleByChannel`) inside an analytical cone volume, managing rapid per-frame ticks across multi-target encounters.

---

## ⚡ The Engineering Challenge: Zero-Tick Floating Damage Numbers

**The Problem:** Combat sandboxes with rapid-fire, multi-target, or piercing weapons frequently spawn hundreds of floating damage number actors. Relying on default actor `Tick` events, runtime `GetAllActors` queries, or unscaled Screen-Space widgets causes massive CPU spikes and severe visual clutter at extreme distances.

**The Solution:**
*   **Zero-Tick Lifecycle:** Completely eliminated ticking on damage indicators (`PrimaryActorTick.bCanEverTick = false`). Despawn timing is natively governed by the engine's internal `InitialLifeSpan`.
*   **Physics-Driven Fountain Ejection:** Launch velocities are driven by `UProjectileMovementComponent` with a randomized lateral impulse along the camera's orthogonal right vector (`CameraRightVector`), enforcing an absolute deadzone to prevent uniform vertical trajectories.
*   **Dual Mathematical Scale Matrix:**
    *   *Magnitude Scaling:* Maps incoming damage linearly within clamped ranges via `FMath::GetMappedRangeValueClamped`.
    *   *Perspective Compensation:* Multiplies root transforms by an inverse distance ratio ($\text{ReferenceDistance} / \text{CurrentDistance}$), preventing distant damage numbers from blowing out screen margins.
*   **Transform Decoupling:** C++ perspective transformations are applied directly to the root component, allowing UMG pop-and-fade scale tracks (`Anim_PopAndFade`) to multiply cleanly without variable overrides or visual popping.

---

## 🛠️ Tech Stack
*   **Engine:** Unreal Engine 5 (UE 5.5 / 5.7)
*   **Languages:** Native C++ (C++17/C++20 standards, Unreal Reflection System), Blueprints (UI, World Triggers)
*   **Framework Architecture:** Composition-based Actor Components, Strategy Pattern, Data-Driven Assets (`UPrimaryDataAsset`)
*   **Physics & Raycasting:** `LineTraceSingleByChannel`, `SweepSingleByChannel`, `FCollisionQueryParams`, Custom Trace Channels
*   **UI System:** Slate & UMG (Screen-space dynamic crosshairs, decoupled element pickers)
