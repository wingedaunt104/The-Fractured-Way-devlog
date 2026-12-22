# The Fractured Way - Changelog

This file tracks development milestones, gameplay systems, improvements, and fixes made during the development of The Fractured Way.
## December 22, 2026

### Added

- **Projectile Dodge Interface:** Implemented a reusable C++ interface connecting the projectile framework to the character's existing animation-driven invincibility system.
- **Projectile Immunity Validation:** Developed `ShouldSkipProjectileReaction` to determine whether projectile impacts should apply knockback or lethal reactions.
- **Impact Immunity Preservation:** Added support for retaining the player's immunity state across deferred projectile destruction events.
- **Direct-Hit Dodge Protection:** Integrated invincibility checks into the Standard Rock's direct-hit ragdoll logic.

### Improved

- **Dodge Mechanics:** Extended the existing invincibility window to support direct projectile collisions and destruction-based reactions.
- **Projectile Framework:** Established reusable immunity checks that can be integrated into existing and future projectile variants.
- **Gameplay Consistency:** Separated initial impact immunity from independently timed secondary explosion checks.

### Fixed

- Resolved an issue causing Chaos Geometry Collection fragments to appear oversized and distorted following changes to projectile spawning.
- Restored the original destruction actor spawning process while preserving the new dodge immunity functionality.
- Added safeguards against projectile movement impulses being applied during active dodge immunity.

### Completed

- **C++ and Blueprint Integration:** Successfully connected the existing dodge invincibility state to the projectile immunity interface.
- **Destruction Scale Correction:** Restored and verified the intended appearance of projectile fragments.
- **Build Verification:** Successfully compiled the Development Editor Win64 build.
  
## December 20, 2026

### Added

- **Secondary Explosion Gameplay:** Implemented `TriggerSecondaryExplosion` within `BP_GoldExplosionController`, allowing both secondary explosions to independently detect and affect nearby players.
- **Secondary Explosion Kill Radius:** Implemented a 100-unit lethal radius and a 200-unit knockback detection radius for both secondary explosions.
- **Directional Ragdoll Physics:** Integrated directional death impulses that launch the player's ragdoll away from the secondary explosion's origin.
- **Dodge Invincibility Frames:** Implemented animation-driven invincibility frames using a `DodgeIFrames` Montage Notify Window and an `IsInvincible` Boolean within `BP_ThirdPersonCharacter`.
- **Custom Gold Explosion Audio:** Integrated a dedicated primary explosion sound and two distinct secondary energy explosion sounds.
- **Randomized Secondary Audio:** Developed `SC_GoldExplosion_Secondary` using randomized sound selection and pitch modulation to reduce repetitive audio.
- **Spatial Audio System:** Created independent sound attenuation assets for primary and secondary explosions, supporting directional stereo panning and distance-based volume reduction.
- **Secondary Camera Shake:** Developed a dedicated Perlin Noise camera shake featuring reduced amplitude, increased frequency, and a shorter duration for secondary explosions.

### Improved

- **Explosion Visual Readability:** Removed the expanding energy ring from secondary explosions to distinguish them from the primary impact and reduce visual clutter.
- **Explosion Audio Range:** Configured primary explosions to remain audible up to 50 meters and secondary explosions up to 30 meters.
- **Gameplay Feedback:** Differentiated primary and secondary explosions through independent audio, camera shake, visual effects, and knockback intensity.
- **Player Collision Accuracy:** Adjusted lethal distance calculations to account for the player's capsule half-height, measuring proximity from the player's feet.
- **Dodge Mechanics:** Integrated precise animation-based immunity windows into secondary explosion detection, rewarding correctly timed dodges.
- **Gameplay Balancing:** Refined secondary explosion kill distance, directional knockback strength, and upward launch velocity.

### Fixed

- Corrected inaccurate lethal radius calculations caused by measuring distance from the center of the player's collision capsule.
- Prevented secondary explosions from applying knockback or death effects during active dodge invincibility frames.
- Added invincibility resets upon dodge animation completion and interruption to prevent persistent player immunity.

### Completed

- **Gold Rock Projectile:** Completed the multi-stage projectile hazard, including Chaos destruction, randomized secondary explosions, custom Niagara VFX, directional knockback, lethal proximity detection, and automatic cleanup.
- **Gold Explosion Audio:** Completed primary and randomized secondary explosion audio with independent spatialization and distance attenuation.
- **Dynamic Camera Feedback:** Completed independent, proximity-based camera shake effects for all three explosion stages.
- **Dodge Invincibility System:** Successfully implemented and tested animation-driven invincibility against secondary gold explosions.
- **Gameplay & Performance Testing:** Completed gameplay balancing, visual refinement, and performance testing for the Gold Rock projectile.
## December 18–19, 2026

### Added

- **Gold Rock Projectile:** Developed a new projectile variant featuring a metallic gold exterior, dedicated destruction behavior, and a multi-stage explosion sequence.
- **Custom Gold Explosion VFX:** Created `NS_TFW_GoldRockBurst`, a multilayer Niagara explosion featuring a central energy flash, animated golden wisps, outward energy streaks, an expanding spherical energy ring, glowing crystal shards, and sparks.
- **Secondary Explosion System:** Created `NS_TFW_GoldRockBurst_Secondary` with independently configured particle counts, visual effects, and explosion scaling.
- **Randomized Explosion Controller:** Developed `BP_GoldExplosionController` to coordinate three sequential explosions with randomized left and right spawn order, configurable distances, and independent timing controls.
- **Custom Gold Materials:** Developed emissive materials for golden sparks, crystal fragments, animated explosion flipbooks, and molten gold surfaces.
- **Physics-Based Crystal Shards:** Integrated eight different 3D shard meshes with randomized scaling, orientation, rotation speed, velocity, gravity, drag, and collision-based destruction.
- **Gold Rock Chaos Destruction:** Created `GC_TFW_GoldRock`, a dedicated Geometry Collection containing 22 fractured pieces for physical rock destruction.
- **Dedicated Destruction Blueprint:** Developed `BP_ProjectileDestruction_Gold` to integrate the gold explosion controller with the existing Chaos destruction, camera shake, audio, and player knockback framework.

### Improved

- **Explosion Visual Fidelity:** Combined animated 8×8 flipbook textures, emissive materials, and layered particle systems to create a more detailed magical explosion.
- **Particle Behavior:** Implemented dynamic heat parameters that reduce shard brightness over their lifespan, alongside randomized movement and natural rotational variation.
- **Explosion Timing & Variation:** Configured the primary explosion to trigger immediately, followed by randomized secondary explosions at 1.5 and 2.0 seconds after impact.
- **Projectile System Reusability:** Extended the existing projectile destruction framework to support independent gold rock behavior while preserving the original projectile variants.
- **Debris Management:** Implemented collision-based Niagara shard removal and retained automatic Chaos debris cleanup.

### Fixed

- Resolved Niagara shards remaining stationary after spawning.
- Corrected explosion flipbooks displaying entire texture sheets instead of individual animation frames.
- Resolved Niagara velocity module dependency errors.
- Fixed crystal shards remaining visible after colliding with environmental surfaces.
- Corrected inconsistent shard orientation and unnatural uniform rotation.
- Resolved Blueprint spawn transform configuration errors during explosion controller integration.

### Completed

- **Primary Gold Explosion VFX:** Completed all six Niagara emitter layers, including the core flash, wisps, energy streaks, energy ring, crystal shards, and sparks.
- **Secondary Explosion VFX:** Completed a smaller, visually distinct secondary explosion variant.
- **Randomized Explosion Sequencing:** Successfully tested staggered explosion timing and randomized side selection independently.
- **Gold Projectile Integration:** Connected the dedicated destruction Blueprint and explosion controller to the gold projectile variant.

### In Progress

- **Secondary Explosion Gameplay:** Implementing independent player knockback, proximity-based camera shake, and spatial explosion audio for both secondary explosions.
- **Dodge Integration:** Ensuring secondary explosions respect the player's dodge invincibility frames.
- **Destruction Material Refinement:** Investigating molten gold material rendering on fractured interior surfaces.
- **Gameplay Balancing:** Refining explosion distances, knockback strength, reaction windows, and hazard difficulty.
- **Performance & Stability Testing:** Evaluating simultaneous Niagara explosions, Chaos debris simulation, repeated projectile impacts, and overall frame-time stability.
- **Projectile Validation:** Continuing in-game testing of gold rock destruction positioning, collision behavior, and explosion sequencing.
  
## December 4, 2026

### Added

- **Flaming Rock Destruction System:** Developed a custom Chaos destruction system for the blue-flaming rock projectile, building upon the existing reusable C++ and Blueprint framework.
- **Custom Geometry Collection:** Created `GC_RockProjectile_Flames` using the working rock destruction asset, with a revised fracture pattern producing fewer, larger stone fragments.
- **Enhanced Explosion Physics:** Duplicated the original rock explosion field into `BP_RockExplosionField_Flames`, allowing stronger outward fragment forces independent of standard rock projectiles.
- **Dedicated Destruction Blueprint:** Created `BP_ProjectileDestruction_Flames_Fixed` to handle the flaming projectile's Chaos destruction and specialized explosion physics.

### Improved

- **Fragment Size & Scattering:** Reduced the fracture count from 18 to approximately 7 larger pieces and increased radial explosion force for more powerful debris scattering.
- **Destruction Positioning:** Corrected Geometry Collection transform offsets and refined uniform scaling to align shattered fragments with the projectile's impact location.
- **Projectile System Reusability:** Preserved the original rock and ruin column destruction systems while establishing independent destruction settings for the Flaming Rock.

### Fixed

- Resolved Chaos fragments teleporting away from the projectile's impact location.
- Fixed destruction meshes appearing at incorrect positions due to Geometry Collection offsets.
- Corrected unnatural fragment behavior through transform adjustments and uniform scaling.
- Resolved Blueprint execution errors involving the explosion field's `CE Trigger` target.
- Fixed inconsistent fracture sizing and restored reliable destruction behavior.

### Completed

- **Flaming Rock Chaos Destruction:** Functional impact-triggered fracturing with larger fragments, corrected positioning, and stronger outward explosion forces.

### In Progress

- **Smoky-Blue Explosion VFX:** Planning a larger Niagara explosion featuring blue energy, dense smoke, and an expanding shockwave.
- **Audio & Camera Shake:** Developing heavier explosion audio and more violent distance-based camera reactions.
- **Area Damage & Knockback:** Planning a lethal explosion radius and stronger ragdoll knockback.
- **Performance Testing:** Preparing to evaluate simultaneous explosions, debris physics, and particle performance.

## **November 2026**

**Engine Upgrade & Optimization:** Upgraded *The Fractured Way* to Unreal Engine 5.8 and optimized Storming Peaks, Forested Lands, and other environments, achieving approximately 12–17 ms frame times in tested areas through reduced foliage, particle effects, and rendering overhead.

**Protagonist Overhaul:** Integrated a realistic protagonist with improved facial features, clothing, skeletal rigging, and physics-based dreadlocks. Developed a separate hair Animation Blueprint with dynamic movement and refined character animations, camera rotation, and checkpoint respawn orientation.

**Chaos Projectile Destruction:** Built a reusable C++ and Blueprint destruction framework using Chaos Geometry Collections, projectile collision detection, radial explosion forces, directional ragdoll impulses, and automatic debris cleanup. Fixed collision, spawning, mantling, and fragment physics issues.

**Explosion VFX & Gameplay:** Developed a multilayer Niagara rock explosion featuring animated dust bursts, custom six-way lighting materials, expanding shockwaves, and residual particles. Integrated impact-triggered effects, direct-hit death reactions, and nonlethal explosion-radius knockback.

**Audio & Camera Feedback:** Added randomized 3D rock explosion sounds with distance attenuation and proximity-based camera shake, while optimizing impact effects for minimal performance overhead.

**In Progress & Planned Improvements:** Expanding the destruction system to additional projectile types, refining explosion effects and gameplay feedback, improving character animations, and continuing performance testing and level development.
## October 2026

- **Storming Peaks Completion:** Completed the main parkour course, including the final traversal sections and level completion trigger. Players can now play through and complete Storming Peaks. Expanded the route with moving rock platforms, ruins, environmental obstacles, and blue flame landmarks.

- **Environment & Visual Guidance:** Improved route readability and environmental composition using blue flames, rock formations, and ruins to guide players through the level. Refined storm lighting, cloud shadows, and ground visibility.

- **Projectile & Level Optimization:** Added distance-based activation for projectile spawners so hazards only fire when the player is within their configured range. Optimized Forested Lands by removing excess trees, grass instances, and redundant trigger boxes while preserving its appearance. Resolved the frame drops previously experienced during traversal and falling in testing.

- **Fixes & Audio:** Fixed moving platforms failing to reset correctly after player death, allowing them to return to their starting positions and be triggered again. Corrected outdoor rain audio playing indoors and added separate indoor rain ambience.

- **In Progress & Planned Improvements:** Continuing work on rain impacts on the player, ground splash effects, and preventing rain from passing through structures. Testing performance across levels and planning an animation overhaul to improve movement presentation and transitions.
## September 2026

- **Storming Peaks Environment:** Began and substantially developed the Storming Peaks parkour level with volumetric storm clouds, atmospheric lighting, lower cloud layers, floating rock formations, ruins, blue environmental flames, modular wall-running surfaces, and an expanded traversal route. Improved fog, lighting, cloud density, environmental composition, level readability, and the Blender-to-Unreal asset workflow.

- **Lightning & Hazards:** Built a dynamic lightning system using Niagara, including randomized background and parkour strikes, localized 3D warning audio, lethal blast zones, player-to-strike distance detection, directional knockback, lightning impact explosions, electric flashes, and outward energy streak effects.

- **Weather & Audio:** Added GPU-simulated player-following rain, automatic rain reattachment after respawn, looping rain ambience, randomized close and distant thunder sound pools, distance-based thunder selection, and realistic thunder delay. Improved storm pacing, spatial audio, thunder variety, and Niagara performance.

- **Death & Ragdoll Systems:** Integrated lightning hazards with the existing death and respawn systems, added physics-based directional ragdoll impulses, supported different impulses for individual hazards, preserved projectile death behavior through fallback logic, and improved overall death feedback.

- **Fixes & Respawn Behavior:** Fixed rain failing to reattach after respawn, projectile deaths breaking the normal respawn sequence, lightning ragdolls launching in the same world direction, and repeating Niagara impact effects. Added moving-platform reset and restart logic so parkour platforms return to their starting state and become usable again after player death.
