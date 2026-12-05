# The Fractured Way - Changelog

This file tracks development milestones, gameplay systems, improvements, and fixes made during the development of The Fractured Way.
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
