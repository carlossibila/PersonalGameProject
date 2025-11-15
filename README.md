# Quest - Game Development Roadmap

This roadmap outlines the major milestones and tasks for completing the Quest game.

---

## 1. Core Gameplay ⚙️

### Player Mechanics
- [x] Player movement (WASD controls with camera-relative movement)
- [x] Player health system (100 HP, damage/heal)
- [x] Sprint functionality (with stamina system)
- [x] CharacterController migration (replaced Rigidbody, fixed movement issues) - **Completed Nov 12, 2025**

### Game Logic
- [x] Car interaction (trigger zone detection)
- [x] Win condition (enter car)
- [x] Lose condition (player health reaches 0)
- [x] Game state management (playing, paused, won, lost)
- [x] Quest reset logic (pause menu restart clears quest state)
- [x] Death handling (returns to main menu, forces new quest randomization)

---

## 2. UI & Menus 🎨

### Main Menu
- [x] Title screen
- [x] Start Game button
- [x] Options/Settings button (placeholder)
- [x] Quit button

### In-Game UI
- [x] Pause menu (ESC key, Resume/Restart/Main Menu/Quit)
- [x] Interaction prompts ("Press E to interact")
- [x] HUD elements (health bar, distance to car)
- [x] Quest panel (displays active quest info and objectives)
- [x] Dialogue panel (shows NPC dialogue with typewriter effect)
- [x] Cards panel (betrayal flavor text and achievement popups)

### End Game Screens
- [x] Win screen (Main Menu button)
- [x] Lose screen (Main Menu button only - restart removed to prevent quest state bugs)

---

## 3. Level Design 🏗️

### Environment
- [ ] Define level layout and flow
- [ ] Gather/import environment assets (buildings, props, terrain)
- [ ] Place environment objects and structures
- [ ] Set up collision and navigation

### Atmosphere & Lighting
- [ ] Lighting setup (directional light, ambient light)
- [ ] Time of day/mood (day, night, sunset, etc.)
- [ ] Post-processing effects (bloom, color grading, etc.)
- [ ] Fog and atmospheric effects

### Audio
- [ ] Background music
- [ ] Ambient sounds
- [ ] Player sound effects (footsteps, jumping, etc.)
- [ ] UI sound effects

---

## 4. Narrative & NPCs 📖

### Story Elements
- [x] Define main story and plot twist (betrayal mechanic)
- [x] Quest system architecture designed
- [x] Quest data structure (ScriptableObjects)
- [ ] Write NPC dialogue content
- [ ] Create multiple quest objectives

### NPC Implementation
- [x] Import/create NPC character model
- [x] NPC interaction system (trigger-based)
- [x] NPC controller (quest assignment, completion)
- [x] NPC animator system (entrance, idle, attack)
- [x] Betrayal cutscene choreography
- [x] NPC dialogue UI system (integrated with quest flow)
- [x] Betrayal and achievement card displays
- [ ] NPC AI/behavior (patrol, idle states)

---

## 5. Polish & Optimization ✨

### Visual Polish
- [ ] Particle effects
- [ ] Animation polish
- [ ] Camera effects (screen shake, etc.)
- [ ] Material and texture refinement

### Technical Polish
- [ ] Performance optimization
- [ ] Bug fixing
- [ ] Input handling refinement
- [ ] Build settings for PC and mobile

### Testing
- [ ] Playtesting sessions
- [ ] Balance adjustments
- [ ] Final bug sweep

---

## Current Focus 🎯

**Completed (2025-10-29):** ✅ Stealth Mechanic Refactor - Rock Throwing & Visibility System (FINAL)
- **Goal:** Transform creature from "fly to player" to "rock-throwing sentry" with distance-based visibility
- **Major Changes:**
  - ✅ Object pooling system for rock projectiles (performance optimization)
  - ✅ Pure event-driven StealthMechanicManager (removes Update() polling, caches attackable creature)
  - ✅ New creature state machine: Hidden → Appearing → Idle → Attacking → Disappearing
  - ✅ Update()-based visibility system (replaces coroutine polling)
  - ✅ Distance-based visibility (30u range with 2u hysteresis to prevent flickering)
  - ✅ Physics-based rock throwing with ballistic trajectory (CalculateThrowStrength)
  - ✅ Burst mode with spread pattern (instant area saturation, not sequential)
  - ✅ Animation integration with Animator triggers (Appear, Attack, Disappear)
  - ✅ Layer-based collision filtering (ThrowRock layer prevents rock-on-rock collisions)
  - ✅ Configurable max throw angle constraint (prevents unrealistic arcs)
- **Files Modified:**
  - `CreatureController.cs` - Complete refactor: removed cooldown, simplified Attack(), burst spread pattern, trigger-based animations
  - `StealthMechanicManager.cs` - Caches attackable creature, eliminates redundant CanAttack checks
  - `RockProjectile.cs` - Auto-assigns to ThrowRock layer, renamed velocity→strength parameter
  - `RockPool.cs` - Renamed ReturnRock→ResetRock, ReturnAllRocks→ResetAllRocks
- **New Documentation:**
  - `REFACTOR_UNITY_SETUP_GUIDE.md` - Complete Inspector field reference
  - `LAYER_AND_ANIMATION_SETUP.md` - Layer collision + Animator state machine setup
- **Status:** ✅ Fully tested and working in Unity

**⚠️ TODO - Future Enhancement:**
- **Review `CalculateThrowStrength()` physics formula:** Current implementation works correctly but may need different calculation approach for specific gameplay feel (e.g., fixed parabola height, different arc styles, etc.). Consider revisiting when tuning difficulty or if trajectory feels wrong.

**Completed (2025-10-20):** ✅ Stealth Mechanic Implementation & Stat Modifier System
- Implemented complete stealth mechanic for QUEST_001_LostKeys
- Created StealthMechanicManager (sprint monitoring, creature attack triggering)
- Created CreatureController (AI behavior: fly to player, damage, return to roof)
- Created StealthUIWarning (pulsing red "!" warning UI component)
- Created PlayerStatModifierController (applies quest-based stat modifications)
- Added SprintSpeed to StatType enum (independent from MoveSpeed)
- Modified PlayerMovement to track sprint state and fire events
- Modified UIManager to support stealth warning panel
- Added public properties to PlayerMovement for stat modification (MoveSpeed, SprintSpeed)
- Documented complete implementation in STEALTH_IMPLEMENTATION.md
- All code complete, awaiting Unity setup (scene configuration, component assignment)

**Completed (2025-10-15):** ✅ Quest UI System & Reset Logic
- Created QuestPanelUI for displaying active quest info and objectives
- Created DialogPanelUI for NPC dialogue with typewriter effect
- Created CardsPanelUI for betrayal flavor text and achievement popups
- Integrated UI with quest system (reads from QuestData ScriptableObjects)
- Fixed quest completion flow (cards show BEFORE quest is marked complete)
- Implemented proper quest reset logic for pause menu restart
- Fixed death screen (removed restart button, only main menu available)
- Updated UIManager with singleton pattern and state tracking
- Resolved Unity Editor errors (null references, coroutine issues)
- Added comprehensive UI setup guide and bug fix documentation

**Previous Session (2025-10-11):** ✅ NPC Betrayal Cutscene System
- Implemented cinematic betrayal choreography
- Added player input control for cutscenes
- Created synchronized attack + death animations
- Added configurable NPC entrance animations (drop/walk)
- Implemented 2-hit combo attack system (kick + punch)

**Next Steps:**
1. ✅ Complete code refactor for rock-throwing creature (DONE - Oct 29)
2. ✅ Complete Unity setup for refactored stealth mechanic (DONE - Oct 29):
   - ✅ Created Rock prefab with RockProjectile component and Rigidbody
   - ✅ Added RockPool GameObject to scene with RockPool component
   - ✅ Updated Creature in quest area prefab with new inspector fields
   - ✅ Setup creature animations with Animator triggers (Appear, Attack, Disappear)
   - ✅ Configured Animator state machine with Exit Time transitions
   - ✅ Created ThrowRock layer for collision filtering
   - ✅ Assigned all references in CreatureController inspector
3. ✅ Test refactored QUEST_001_LostKeys gameplay loop (DONE - Oct 29):
   - ✅ Distance-based visibility (appears at 30u, disappears at 32u)
   - ✅ Jump-in/jump-out animations play correctly
   - ✅ Rock throwing with physics arc trajectory
   - ✅ Burst mode spawns multiple rocks with spread pattern (no collisions)
   - ✅ Sprint detection triggers attacks correctly
   - ✅ Object pooling works without memory leaks
4. ⏳ Polish stealth mechanic:
   - Add particle effects for jump-in, throw, and jump-out (optional)
   - Add audio clips for animations (optional)
   - Fine-tune throw force and angle for desired difficulty
   - Consider alternative physics formula for CalculateThrowStrength (if needed)
5. ⏳ Begin planning QUEST_002 (Combat mechanic)

---

## Notes & Ideas 💡

- Plot twist involves an NPC character
- Car serves as the game's win condition
- Player health system implemented with visual health bar

---

## Scripts Created 📝

### Core Systems
- `GameManager.cs` - Singleton game state management
- `GameConstants.cs` - Shared constants for quest system

### Player Systems
- `PlayerMovement.cs` - Physics-based movement with New Input System
- `PlayerHandler.cs` - Player health, stamina, and death animation
- `CinemachineCameraController.cs` - Camera control

### Quest System
- `QuestData.cs` - ScriptableObject for quest definitions (StatType enum includes SprintSpeed)
- `QuestManager.cs` - Quest pool management, assignment, completion
- `QuestTracker.cs` - Objective progress tracking
- `Collectible.cs` - Collectible items for quest objectives
- `QuestSystemTester.cs` - Testing utilities
- `PlayerStatModifierController.cs` - Applies quest stat modifiers (health, stamina, speed, etc.)

### Quest Mechanics System
- `StealthMechanicManager.cs` - Stealth gameplay orchestrator (sprint monitoring, creature triggering) [REFACTORED]
- `CreatureController.cs` - Creature AI (rock-throwing sentry with visibility states) [REFACTORED]
- `RockProjectile.cs` - Physics-based projectile with damage on collision (NEW)
- `RockPool.cs` - Object pooling system for rock projectiles (NEW)
- `StealthUIWarning.cs` - Pulsing warning UI for stealth mechanic

### NPC System
- `NPCController.cs` - NPC interaction, quest assignment, betrayal trigger
- `NPCAnimator.cs` - Entrance animations, betrayal cutscene choreography

### Map System
- `MapSpawner.cs` - Dynamic quest area spawning/destruction

### UI Systems
- `UIManager.cs` - Manages all UI panels and screens (singleton)
- `MainMenuUI.cs` - Handles main menu button interactions
- `HealthBarUI.cs` - Updates health bar UI
- `DistanceDisplay.cs` - Shows distance to car in HUD
- `QuestPanelUI.cs` - Displays active quest info and objective progress
- `DialogPanelUI.cs` - Shows NPC dialogue with typewriter effect (singleton)
- `CardsPanelUI.cs` - Displays betrayal and achievement popups (singleton)

### Interaction Systems
- `CarInteraction.cs` - Car trigger and interaction system

---

---

## Documentation 📚

**Development Guides (in myDevelopment folder):**
- `ROADMAP.md` - This file, overall project roadmap
- `QUEST_SYSTEM_ARCHITECTURE.md` - Quest system design and flow
- `UI_SETUP_GUIDE.md` - Step-by-step Unity Editor UI setup instructions
- `BUG_FIXES.md` - Detailed bug fixes and solutions for UI system

**Implementation Docs (in project root):**
- `STEALTH_IMPLEMENTATION.md` - Complete stealth mechanic technical documentation
- `PROGRESS.md` - Daily development progress tracking log (coming soon)

---

**Last Updated:** 2025-10-20
