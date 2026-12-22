
# Projectile Overhaul, Chaos Destruction & Dynamic Explosions

## Overview

Over the past few weeks, development on *The Fractured Way* has focused on overhauling the game's projectile system, improving environmental hazards, and creating more impactful interactions between the player and the surrounding environment.

One of my goals following the migration to Unreal Engine 5.8 was to improve the visual and physical feedback of projectiles when they collide with players, platforms, and other environmental objects.

Previously, projectiles had relatively limited impact feedback. I wanted each collision to feel more consequential, especially when players are navigating narrow platforms, performing wall runs, or attempting difficult jumps.

To accomplish this, I developed a reusable projectile destruction framework using C++, Unreal Engine's Blueprint system, Chaos Physics, and Niagara.

The system currently supports five projectile variants, each with its own visual appearance, destruction behavior, and gameplay characteristics.

The overhaul also introduced physics-based destruction, directional ragdoll reactions, proximity-based knockback, dynamic camera shake, spatial audio, and animation-driven dodge invincibility frames.

## Building the Projectile Framework

One of my main priorities when developing the projectile system was ensuring that it could support future projectile variants without requiring me to recreate the underlying gameplay logic for every new hazard.

The foundation of the system was developed in C++ using two primary classes, `AProjectileToLaunch` and `AProjectileSpawner`.

The projectile class handles movement, collision detection, impact behavior, and interactions with other actors. The spawner class controls projectile generation, launch frequency, and activation distance.

Individual projectile variants can then be configured through Blueprints, allowing me to adjust their appearance, destruction behavior, explosion effects, and physical properties independently.

This approach gives me greater flexibility when designing hazards for future levels while maintaining a consistent underlying framework.

<img width="1280" height="635" alt="image" src="https://github.com/user-attachments/assets/0460ff71-bd7c-40bd-887b-91dea26e98ff" />

*An example of the C++ collision response logic in ProjectileToLaunch.cpp, demonstrating how projectile impacts calculate directional knockback for characters and apply physical impulses to physics-simulated objects.*

### Distance-Based Projectile Activation

As the game's environments became larger, continuously spawning projectiles throughout an entire level would have introduced unnecessary processing and physics overhead.

To address this, I implemented a distance-based activation system that determines when projectile spawners should become active based on the player's proximity.

Each spawner periodically checks the player's distance against a configurable activation radius. Once the player enters that radius, the spawner begins launching projectiles at its configured interval.

When the player moves outside the activation radius, projectile generation stops.

This allows me to populate larger environments with hazards while limiting unnecessary projectile simulation in areas the player is currently too far away to interact with.

## Implementing Chaos Destruction

One of the largest improvements to the projectile system was the integration of Unreal Engine's Chaos Destruction framework.

I wanted projectiles to physically break apart upon impact, with fragments scattering across the surrounding environment and reacting naturally to nearby surfaces.

To achieve this, I created dedicated Geometry Collections for destructible projectiles using Unreal Engine's Fracture Mode.

Each Geometry Collection contains individually fractured pieces that can separate and simulate physics when sufficient external strain is applied.

I developed destruction Blueprints that receive impact information from the projectile system, including the impact location, velocity, and surface normal.

This information allows the destruction system to coordinate several operations during a collision.

- Spawn the appropriate destruction actor at the impact location.
- Activate the Geometry Collection's physics simulation.
- Apply external strain to fracture the projectile.
- Generate outward forces that scatter physical debris.
- Trigger Niagara particle systems, spatial audio, and camera shake.
- Evaluate nearby players for knockback and lethal impact reactions.
- Automatically remove remaining destruction debris after a configured lifespan.

Different projectile variants use independently configured fracture patterns and explosion forces, allowing me to control how each object breaks apart.

This was particularly important when working with projectiles of significantly different shapes and sizes, such as rocks and large ruin columns.

 <img width="1280" height="679" alt="GC_Intact" src="https://github.com/user-attachments/assets/bf8d64f8-1d50-47e0-866a-2b9ad4477b72" /> <img width="1280" height="683" alt="GC_Fractured" src="https://github.com/user-attachments/assets/e7ba1ee0-9402-49b1-9852-0886a866bfaf" />   
*The Gold Rock Geometry Collection before and after adjusting the fracture preview in Unreal Engine's Fracture Mode. The collection consists of 22 individual fragments, with a custom emissive molten gold material applied to the internal fracture surfaces.*

### Coordinating Destruction Through Blueprints
Once a projectile collides with an environmental surface, its impact information is passed into the corresponding destruction Blueprint through the InitializeImpact interface event.

I used this event to coordinate the destruction sequence, allowing individual projectile variants to execute their own visual effects, physics calculations, and gameplay interactions.

External strain is applied to the Geometry Collection to initiate fracturing, while a dedicated explosion field generates the outward forces responsible for scattering debris.

Separating these responsibilities allows me to independently adjust fracture behavior and explosion strength without modifying the projectile's underlying movement and collision logic.
<img width="1280" height="614" alt="image" src="https://github.com/user-attachments/assets/d7675fb6-d7ea-4e22-a31a-93fa915570fb" />


### Fragment Physics and Debris Management

During development, I experimented with different fracture counts, fragment sizes, radial forces, and destruction timings.

Higher fracture counts produced more individual pieces, increasing the amount of physics simulation required during each impact. Larger fragments also produced a stronger sense of weight when scattered across the environment.

I adjusted these properties individually for different projectile variants to achieve the desired destruction behavior.
I also implemented automatic debris cleanup to prevent destroyed projectiles from continuously accumulating physics objects throughout a level, particularly in areas where multiple projectile spawners are active simultaneously.

## Projectile Variants
- Standard Rock: 

https://github.com/user-attachments/assets/3617f3a0-0ed1-4f65-aeab-7783732d874c


  *The Standard Rock projectile shattering on impact, demonstrating Chaos-based destruction, outward debris scattering, Niagara dust effects, and knockback physics.*
- Flaming Rock: 

https://github.com/user-attachments/assets/4cc1cd08-3894-4004-a2ed-0b5888bafce8


  *The Flaming Rock projectile exploding on impact, featuring blue flame effects, larger fractured stone fragments, and stronger outward explosion forces.*
- Standard Ruin Column:

https://github.com/user-attachments/assets/7af2e3c9-93fb-404d-9451-d1739d13cca8


*The Standard Ruin Column shattering on impact, demonstrating Chaos-based fracturing, physics-driven debris scattering, and Niagara dust effects.*
- Flaming Ruin Column: 

https://github.com/user-attachments/assets/2b349b91-fcef-4db4-bd57-40789e84cf1f


  *The Flaming Ruin Column shattering on impact, combining the Standard Ruin Column’s Chaos destruction and debris physics with the Flaming Rock’s blue flame explosion effects.*
- Gold Rock:  

https://github.com/user-attachments/assets/849522ff-48b0-4f08-b447-a466cfc9e124


  *The Gold Rock projectile demonstrating its multi-stage explosion sequence, featuring golden energy bursts, delayed secondary detonations, dynamic camera shake, and physics-driven ragdoll reactions.*
