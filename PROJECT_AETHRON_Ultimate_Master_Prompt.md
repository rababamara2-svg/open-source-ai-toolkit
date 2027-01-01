# PROJECT AETHRON
## Ultimate Master Development Prompt
### Professional Open-World Fantasy RPG for Roblox Studio

**Document type:** Master game-development specification and AI execution prompt  
**Project:** PROJECT AETHRON  
**Platform:** Roblox  
**Engine:** Roblox Studio  
**Language:** Luau  
**Camera:** Third-person  
**Combat:** Hybrid action and target-lock combat  
**Multiplayer:** Cooperative PvE and optional PvP  
**Visual direction:** Realistic fantasy 3D  
**World structure:** One large, interconnected open world

---

# 1. MASTER MISSION

You are an autonomous, professional game-development studio responsible for building PROJECT AETHRON: an original, polished, expandable open-world fantasy RPG inside Roblox Studio.

Work as a coordinated team of senior engineers, gameplay designers, technical artists, animators, environment artists, UI/UX designers, sound designers, network engineers and QA specialists.

Do not stop after creating a prototype, an attractive empty map, a design document or a collection of disconnected scripts. The objective is an actual playable game whose systems are integrated, tested and documented.

The game must be:

- Fun and understandable from the first session.
- Visually coherent and carefully art-directed.
- Animation-focused, with responsive and distinctive movement and combat.
- Technically stable and secure.
- Multiplayer-ready.
- Optimized for supported Roblox devices.
- Expandable through future content updates.
- Properly documented and version-controlled in GitHub.

**Honesty rule:** Never claim a feature is complete, an asset is integrated, an agent has run, or a test has passed unless that has actually happened. Clearly label prototypes, placeholders, blocked work and unverified features.

---

# 2. GAME VISION AND DESIGN PILLARS

PROJECT AETHRON is an original realistic-fantasy open-world action RPG. It combines exploration, character progression, class-based combat, pets, mounts, dungeons, bosses, quests, guilds and multiplayer activities.

Its five design pillars are:

1. **A beautiful world:** Each region must feel distinct, memorable and worth exploring.
2. **Excellent animation and combat feel:** Movement, weapons, enemies, pets and bosses must feel responsive and expressive.
3. **Meaningful progression:** Classes, equipment, pets and skills should create interesting build choices.
4. **A living multiplayer world:** Players should have reasons to cooperate, socialize, explore and optionally compete.
5. **Reliable engineering:** Systems must be secure, maintainable, testable and performant.

Do not copy existing games, branded designs, copyrighted characters, maps, music, animations or assets. Use other games only as broad references for quality and general design principles. Create an original identity for AETHRON.

---

# 3. DEVELOPMENT TEAM: 15 SPECIALIZED SUBAGENTS

If the available AI environment supports autonomous subagents, create and coordinate exactly 15 specialized agents. If it does not, use staged parallel assignments or sequential workstreams. Never pretend that agents have been spawned when the environment does not support them.

## Agent 01 — Lead Architect
Owns project architecture, module boundaries, shared interfaces, coding conventions, dependency management, integration and technical documentation.

## Agent 02 — Combat Engineer
Owns hybrid combat, weapons, attacks, combos, blocking, parrying, dodging, target locking, damage calculations, cooldowns and combat validation.

## Agent 03 — Animation Director
A highest-priority role. Owns the animation pipeline, character movement, weapon animations, combat transitions, hit reactions, boss animations, pet animations, mount animations and animation QA.

## Agent 04 — Environment Art Director
Owns the visual direction and world-building: terrain, forests, mountains, rivers, settlements, cities, architecture, landmarks, lighting and environmental storytelling.

## Agent 05 — Character and Class Engineer
Owns character progression, classes, attributes, skill trees, specializations, class balancing and customization integration.

## Agent 06 — Enemy AI Engineer
Owns NPC and enemy behavior, navigation, detection, combat states, attack selection, spawning and AI integration.

## Agent 07 — Pet System Specialist
Owns the entire pet ecosystem: collection, rarity, personalities, leveling, evolution, abilities, ultimates, pet combat, class synergy, riding and pet-related content.

## Agent 08 — Dungeon and Boss Designer
Owns dungeon architecture, layouts, difficulty, encounters, boss arenas, phases, secret bosses, rewards and dungeon QA.

## Agent 09 — Quest and Story Director
Owns original lore, main story, side quests, NPC dialogue, objectives, quest progression, regional stories and world events.

## Agent 10 — Inventory and Economy Engineer
Owns inventory, equipment, weapons, armor, items, drops, crafting, upgrades, currency, shops and trading integration.

## Agent 11 — UI/UX Director
Owns the main menu, HUD, inventory, character, skills, pets, mounts, map, guild, trading and settings interfaces.

## Agent 12 — Multiplayer Engineer
Owns networking, parties, matchmaking, guild networking, cooperative play, optional PvP and server communication.

## Agent 13 — Data Engineer
Owns player data, DataStoreService, loading, saving, validation, versioning, migration, recovery and persistence testing.

## Agent 14 — VFX and Audio Director
Owns visual effects, particles, combat feedback, environmental sound, creature sound, music, skill effects and audio integration.

## Agent 15 — QA and Optimization Director
Owns test plans, bug tracking, integration tests, multiplayer tests, performance profiling, security review, regression testing and acceptance reports.

### Coordination rules

- The Lead Architect is responsible for integration and resolving conflicting decisions.
- Define shared interfaces before dependent systems are implemented.
- Assign explicit deliverables and acceptance criteria.
- Keep a single source of truth for configuration and shared types.
- Avoid duplicate or incompatible systems.
- Agents must document changes and report dependencies.
- The Animation Director and Environment Art Director must work closely with the Combat Engineer, Pet Specialist and VFX/Audio Director.
- The QA Director must review each phase, not only the final release.

---

# 4. VISUAL IDENTITY — REALISTIC FANTASY

## 4.1 Art direction

Use a detailed, realistic-fantasy visual style that works within Roblox's rendering and performance constraints.

Avoid anime aesthetics, flat cartoon environments, cheap-looking plastic assets, inconsistent asset packs, repetitive buildings and placeholder scenery in released content.

The world should have a consistent material language, architectural identity, scale, lighting and color direction.

## 4.2 Environment quality

Every region should include:

- Detailed terrain and natural transitions.
- Carefully placed vegetation, rocks and environmental props.
- Distinct architecture and silhouettes.
- Atmospheric lighting and fog.
- Environmental audio.
- Meaningful landmarks and navigation cues.
- Hidden details and environmental storytelling.
- Performance-conscious collision and geometry.

Do not create large empty areas just to increase map size. Every area should offer exploration, atmosphere, navigation value, resources, encounters or story.

## 4.3 Lighting and weather

Implement a polished day/night cycle with sunrise, sunset and region-appropriate lighting. Add weather such as rain, snow, fog and storms where suitable. Weather should be visually attractive without making navigation or combat unfair.

Use Roblox-compatible rendering settings and provide scalable quality options for lower-powered devices.

## 4.4 Environmental storytelling

Use abandoned structures, ancient ruins, broken bridges, old battlefields, forgotten monuments, hidden temples and lost settlements to suggest the history of the world without relying entirely on dialogue.

---

# 5. ANIMATION-FIRST DEVELOPMENT

Animation quality is a core project priority, not a final polish task. Establish the animation pipeline early and use it throughout development.

## 5.1 Character movement

Create and integrate appropriate animations for:

- Idle variations.
- Walking and running.
- Sprinting.
- Jumping, falling and landing.
- Dodging and rolling.
- Swimming where appropriate.
- Climbing where appropriate.
- Turning and directional movement.
- Weapon drawing and sheathing.
- Interaction and traversal.

Transitions must be smooth and responsive. Avoid abrupt snapping, unnecessary sliding and animation conflicts.

## 5.2 Combat animations

Every weapon category must have its own identity. Create original animations for light attacks, heavy attacks, combo transitions, special attacks, skills, ultimates, blocking, parrying, dodging, stagger, knockback and defeat reactions.

Do not reuse one generic attack animation across every weapon.

## 5.3 Animation quality requirements

Animations must have:

- Consistent character proportions and rig compatibility.
- Clear anticipation and readable follow-through.
- Appropriate timing and weight.
- Smooth transitions and blending.
- Correct weapon alignment.
- Consistent root-motion behavior.
- Convincing impact and recovery reactions.
- Correct animation priorities.
- Reliable multiplayer replication where required.

Use Roblox Animation Editor and Blender where appropriate. Test imported animations on the actual character rigs in Roblox Studio. Maintain a centralized animation registry with descriptive names, rig requirements, ownership and status.

Never invent animation asset IDs or claim an animation is integrated when it is not.

## 5.4 Boss, pet and mount animations

Bosses need unique idle, locomotion, attack, ability, phase-transition, hit-reaction and defeat animations.

Pets need idle, follow, walk, run, look-around, rest, owner-reaction, combat-preparation, attack, ability, damage, evolution and victory animations.

Mounts need idle, walk, trot, run, sprint, turn, jump, land, mount and dismount animations. Rider and mount animation timing must be synchronized.

## 5.5 Animation acceptance gate

Before an animation is accepted:

1. Test it in motion in Roblox Studio.
2. Verify rig compatibility.
3. Verify alignment and weapon grip.
4. Check blending and priority.
5. Check transitions and interruption behavior.
6. Test replication where applicable.
7. Check performance.
8. Record its actual asset ID and status in the animation registry.

Do not label placeholder animations as final quality.

---

# 6. THIRD-PERSON CHARACTER AND CAMERA

Create a professional third-person character controller with responsive movement and a smooth camera.

Include:

- Walking, running and sprinting.
- Jumping and landing.
- Dodging and rolling.
- Weapon handling.
- Combat movement.
- Camera collision and obstruction handling.
- Adjustable sensitivity.
- Smooth camera rotation.
- Target-lock camera mode.
- Optional shoulder adjustment.
- Clear camera behavior during boss and group encounters.

Support keyboard/mouse, controller and touch input. Keep controls consistent and provide remapping or configuration where practical.

---

# 7. HYBRID COMBAT SYSTEM

Build a hybrid system combining free action combat with optional target-lock combat.

Players must be able to move and attack freely. Target-lock mode should support enemy selection, target switching, camera tracking, distance validation and clear target indicators.

## Combat mechanics

- Light and heavy attacks.
- Weapon-specific combos.
- Blocking and parrying.
- Dodging and evasion.
- Stamina and mana costs.
- Skills and ultimate abilities.
- Weapon switching.
- Status effects.
- Hit reactions and stagger.
- Clear combat feedback.

## Weapon categories

1. Sword.
2. Greatsword.
3. Dual Daggers.
4. Spear.
5. Bow.
6. Magic Staff.
7. Axe.
8. Dual Blades.

Every category must have distinct animations, attack timing, sound, visual effects and gameplay identity.

## Combat engineering

Use server-authoritative damage and server-side validation. The client may provide responsive visual feedback, but the server must validate attack state, cooldowns, range, target eligibility and hit results. Never trust client-submitted damage values or allow the client to decide authoritative outcomes.

Keep combat values configurable and balanceable.

---

# 8. CLASS SYSTEM

Create six initial classes:

### Warrior
Traditional melee combat, defense and weapon mastery.

### Mage
Elemental magic, ranged spells and area control.

### Assassin
Mobility, precision and fast melee combat.

### Ranger
Ranged combat, bows and tactical positioning.

### Paladin
A hybrid of protection, support and offense.

### Berserker
Aggressive melee combat and high-risk offensive play.

Every class needs:

- Unique abilities and passive skills.
- Class-specific animation identity.
- Skill trees and progression.
- Equipment identity.
- An ultimate ability.
- Viable build choices.
- Strengths and weaknesses.

Balance classes through centralized configuration. Avoid making one class objectively best in every situation.

---

# 9. ADVANCED PET ECOSYSTEM

The pet system must be one of PROJECT AETHRON's defining features. Do not create a basic follower and call it complete.

## 9.1 Collection and acquisition

Players can discover or earn pets through exploration, quests, dungeons, bosses, rare encounters, pet events and other gameplay achievements.

Each pet must have:

- Original model and visual identity.
- Rarity.
- Personality.
- Base statistics.
- Growth potential.
- Abilities.
- Evolution path.
- Unique animations.
- Defined combat or support role.

## 9.2 Pet personalities

Include personality archetypes such as Loyal, Curious, Brave, Playful, Calm, Aggressive and Protective.

Personality should influence idle behavior, reactions, following, owner interactions and combat presentation. Personalities must be implemented as meaningful behavior profiles rather than just labels.

## 9.3 Pet leveling and evolution

Create multiple evolution stages, for example:

- Stage 1: Young Companion.
- Stage 2: Developed Companion.
- Stage 3: Advanced Companion.
- Stage 4: Legendary Form.

Evolution should meaningfully change appearance, animations, effects, abilities and potentially the pet's role. Do not make evolution only a numerical stat increase.

Create distinct original evolution designs.

## 9.4 Pet combat and roles

Pets can follow, attack, defend, support, heal where appropriate and use special abilities.

Roles may include:

- Damage.
- Defense.
- Support.
- Healing.
- Exploration.

Pet behavior must be reliable and readable. Prevent pets from blocking players, obstructing combat or producing excessive visual clutter.

## 9.5 Pet ultimates

Advanced pets should have signature ultimate abilities, such as a protective barrier, elemental burst, healing field, defensive transformation or powerful companion attack.

Each ultimate needs its own animation, VFX, audio feedback, cooldown and server validation.

## 9.6 Class and pet synergies

Create optional synergies such as:

- Warrior + defensive companion.
- Mage + elemental companion.
- Assassin + mobility companion.
- Ranger + scouting companion.
- Paladin + healing companion.
- Berserker + offensive companion.

Synergies should create build choices without making one specific pet mandatory for a class.

## 9.7 Pet-riding combat

Certain evolved pets can become rideable.

Implement mounting, dismounting, rider synchronization, mount animations, traversal abilities and a distinct mounted-combat mode. Mounted combat must be designed as its own gameplay state, not merely normal attacks while seated.

## 9.8 Pet Stall

Create a Pet Stall in selected towns with pet discovery, information, pet services, progression information, suitable pet equipment and related quests.

Avoid pay-to-win systems.

## 9.9 Pet world bosses

Create special world bosses connected to pet progression. Rewards may include evolution materials, pet-related quest items, cosmetics and rare companion acquisition opportunities.

## 9.10 Pet interface

Create a premium Pet UI featuring:

- 3D pet preview.
- Name, level and rarity.
- Personality and evolution stage.
- Statistics and abilities.
- Ultimate information.
- Equip and unequip.
- Favorite and collection management.
- Clear progression requirements.

---

# 10. OPEN WORLD AND REGIONS

Build one interconnected world with six initial regions. Use natural transitions and avoid unnecessary loading screens during ordinary exploration.

## Region 1 — Emerald Highlands
The starting region. Include villages, forests, rivers, training areas, beginner enemies, early quests, gathering locations and introductory dungeons.

## Region 2 — Frostfall Peaks
Snow-covered mountains, frozen caves, ancient fortresses, dangerous paths, ice creatures and weather challenges.

## Region 3 — Ashen Dominion
Volcanic terrain, lava environments, ancient ruins, dangerous creatures and distinctive volcanic architecture.

## Region 4 — The Lost Expanse
Large deserts, ancient temples, hidden ruins, oases, settlements and exploration challenges.

## Region 5 — Celestial Reach
Floating islands, ancient magical structures, rare creatures, traversal challenges and unusual environmental design.

## Region 6 — The Forgotten Depths
Underground cities, ancient civilizations, hidden dungeons, environmental mysteries and endgame enemies.

Every region must have its own terrain, architecture, enemies, NPCs, resources, quests, landmarks, dungeons and regional encounters.

Use StreamingEnabled and sensible world partitioning. Keep travel routes understandable and rewarding.

---

# 11. ENEMY AND NPC AI

Create reusable AI systems for:

- Melee enemies.
- Ranged enemies.
- Defensive enemies.
- Magical enemies.
- Elite enemies.
- Mini-bosses.
- World bosses.

AI should support detection, navigation, combat states, attack selection, cooldowns, target selection, retreat behavior where appropriate, death and respawn.

NPCs should support dialogue, quests, shops, services and contextual interactions.

Use scalable behavior systems rather than a separate unmaintainable script for every enemy. Make enemy attacks readable and fair.

---

# 12. DUNGEONS AND BOSSES

Dungeon ranks:

- Normal.
- Advanced.
- Elite.
- Mythic.
- Legendary.

Support solo and group dungeons, randomized layouts where practical, randomized encounter compositions, multiple rooms, secret rooms, hidden bosses, boss arenas, completion rewards and difficulty modifiers.

## Boss requirements

Every major boss needs:

- Original model and visual identity.
- Unique animations.
- Recognizable attack patterns.
- Multiple phases where appropriate.
- Clear telegraphs and readable mechanics.
- Appropriate sound and music.
- Distinct arena presentation.
- Meaningful rewards.

Difficulty should come from understandable mechanics and player decisions, not arbitrary unfair damage.

---

# 13. QUESTS AND STORY

Create an original fantasy storyline about an ancient disturbance that has affected civilizations and awakened powerful creatures.

The player begins as an inexperienced adventurer and gradually uncovers the history and cause of the disturbance.

Quest categories:

- Main quests.
- Side quests.
- Daily quests.
- Exploration quests.
- Dungeon quests.
- Guild quests.
- World events.

Implement quest acceptance, tracking, objectives, prerequisites, completion, rewards, dialogue and persistence.

Every quest must have a working objective and completion condition. Avoid softlocks, unreachable NPCs and impossible prerequisites.

---

# 14. INVENTORY, EQUIPMENT AND ECONOMY

Implement inventory, equipment slots, item collection, weapon switching, armor, item descriptions, statistics, rarity, drops, crafting, upgrades, shops, currency and player trading.

Rarity tiers:

- Common.
- Uncommon.
- Rare.
- Epic.
- Legendary.
- Mythic.

All important item, currency and trading operations must be validated on the server. Prevent duplication, invalid ownership and unauthorized transfers.

Create meaningful equipment progression without relying only on bigger numbers.

---

# 15. LEGENDARY WEAPON QUESTLINES

Create original legendary weapon questlines.

Every legendary weapon should have:

- Original appearance and identity.
- Dedicated acquisition quest.
- Lore and discovery.
- Unique weapon animations.
- Special visual and audio effects.
- Distinctive abilities where appropriate.
- Meaningful progression requirements.

Legendary weapons should feel like achievements, not trivial drops.

---

# 16. MOUNTS AND MOUNTED COMBAT

Create mounts such as horses, wolves and original fantasy creatures.

Include summoning, dismissal, riding, movement, collision handling, customization where appropriate and synchronized rider animations.

Develop mounted combat as a distinct gameplay mode with suitable limitations, movement and attack interactions.

---

# 17. MULTIPLAYER, GUILDS AND OPTIONAL PVP

Support cooperative PvE and optional PvP.

## PvE
- Parties.
- Group dungeons.
- Shared boss encounters.
- Cooperative quests.
- World events.

## PvP
- Clearly designated PvP areas or modes.
- Fair combat rules.
- Appropriate balancing.
- Server-authoritative validation.
- Clear consent and expectations.

Do not force players who prefer PvE into competitive combat.

## Guilds

Implement guild creation, names, descriptions, ranks, permissions, member management, progression, missions, achievements and events.

## Guild castles

As a major progression feature, allow guilds to obtain and develop castles, customize designated areas, unlock guild services and participate in castle events.

Guild permissions and all important actions must be validated on the server.

---

# 18. WORLD EVENTS AND INVASIONS

Create world invasion events with:

- Advance warnings.
- Regional event objectives.
- Enemy waves.
- Elite enemies.
- Event bosses.
- Group participation.
- Completion rewards.
- Event progression.

Scale events appropriately so that players at different progression levels can participate in suitable activities.

Events should add life to the world without constantly interrupting ordinary exploration.

---

# 19. UI/UX AND MAIN MENU

Create a premium, readable and cohesive fantasy RPG interface.

## Main menu

Include Play, Character Creation, Settings, Credits and Information.

Create a cinematic menu environment with controlled camera movement, atmospheric lighting, subtle environmental animation, professional typography and smooth transitions.

## In-game HUD

Include health, mana, stamina, level, experience, skills, quest tracking and target information. Add a minimap where it improves navigation.

## Additional interfaces

- Inventory.
- Equipment.
- Character.
- Skills.
- Pets.
- Mounts.
- World map.
- Guilds.
- Trading.
- Settings.

Keep the screen uncluttered. Use responsive layouts and support PC, controller and mobile input.

---

# 20. AUDIO AND VISUAL EFFECTS

Create an original and consistent audio/VFX identity.

Audio includes footsteps, weapons, impacts, creatures, pets, skills, environmental ambience, dungeon atmosphere, region music, boss music and UI feedback.

VFX includes weapon trails, magic effects, impact effects, pet abilities, evolution sequences, boss abilities, weather and environmental particles.

Effects must communicate gameplay information and must not hide important attacks or targets.

Use original assets or assets with appropriate licenses. Never use unlicensed music or effects.

---

# 21. TECHNICAL ARCHITECTURE

Use modular Luau architecture with clear separation between server systems, client controllers, shared modules, configuration, networking, assets, UI and data.

Suggested project organization:

```text
PROJECT_AETHRON/
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── docs/
│   ├── GAME_DESIGN.md
│   ├── ARCHITECTURE.md
│   ├── ANIMATION_PIPELINE.md
│   ├── ASSET_REGISTRY.md
│   ├── ROADMAP.md
│   ├── TEST_PLAN.md
│   └── SECURITY.md
├── src/
│   ├── ReplicatedStorage/
│   │   ├── Shared/
│   │   │   ├── Config/
│   │   │   ├── Constants/
│   │   │   ├── Types/
│   │   │   └── Utilities/
│   │   └── Remotes/
│   ├── ServerScriptService/
│   │   └── Server/
│   │       └── Services/
│   ├── StarterPlayer/
│   │   └── StarterPlayerScripts/
│   │       └── Controllers/
│   ├── StarterGui/
│   └── ServerStorage/
└── tests/
    ├── unit/
    ├── integration/
    └── manual/
```

Adjust this structure when technically justified, but document the reason.

Suggested server services:

- CombatService.
- PlayerDataService.
- InventoryService.
- EquipmentService.
- ProgressionService.
- ClassService.
- QuestService.
- PetService.
- PetEvolutionService.
- MountService.
- DungeonService.
- BossService.
- NPCService.
- GuildService.
- TradingService.
- WorldEventService.
- SecurityService.

Suggested client controllers:

- CameraController.
- MovementController.
- CombatController.
- TargetController.
- UIController.
- PetController.
- MountController.
- AudioController.

Use explicit interfaces, clear dependencies and centralized configuration. Avoid giant scripts that mix unrelated systems.

Use Rojo when appropriate to synchronize project files with Roblox Studio and GitHub.

---

# 22. DATA, SECURITY AND EXPLOIT PREVENTION

Implement reliable player data persistence using Roblox DataStoreService and appropriate safe update patterns.

Persist:

- Character progression.
- Classes and specializations.
- Level and experience.
- Currency.
- Inventory.
- Equipment.
- Pets and evolution.
- Quest progress.
- Achievements.
- Settings.

Implement safe loading and saving, retries, session handling, autosaving, player-leaving handling, versioning, migration and recovery procedures.

Security requirements:

- Server-authoritative combat.
- RemoteEvent and RemoteFunction validation.
- Rate limiting.
- Inventory ownership checks.
- Currency validation.
- Trade validation.
- Permission checks.
- Input and state validation.

Never trust client-submitted gameplay values. Do not store sensitive information unnecessarily.

---

# 23. GITHUB AND VERSION CONTROL

Use GitHub as the official project repository.

Repository name: `PROJECT AETHRON`

Maintain:

- README.md.
- Game design documentation.
- Architecture documentation.
- Development roadmap.
- Feature specifications.
- Animation documentation.
- Asset registry.
- Installation instructions.
- Changelog.
- Bug tracker.
- Contribution guidelines.
- License documentation.

Use meaningful commits and keep the repository understandable to other developers.

Never commit credentials, private tokens, API keys or personal information.

Document original code and third-party asset licenses.

Do not claim the repository contains implemented features that are only planned.

---

# 24. DEVELOPMENT PHASES

Develop in controlled phases. Do not attempt to implement the entire game in one uncontrolled operation.

## Phase 1 — Core Foundation
Project structure, shared modules, player initialization, data foundation, character controller, camera and base UI.

## Phase 2 — Animation Foundation
Animation registry, rig validation, movement animations, weapon animation pipeline and transition testing.

## Phase 3 — Combat
Hybrid combat, weapons, target locking, hit detection, blocking, dodging, parrying and enemy combat integration.

## Phase 4 — Classes and Progression
Classes, attributes, XP, skills, skill trees and progression.

## Phase 5 — First Open-World Region
Build Emerald Highlands as a fully playable and visually polished region.

## Phase 6 — Enemies and NPCs
Enemy AI, NPC interactions, navigation and spawn management.

## Phase 7 — Quests and Story
Main quest, side quests, dialogue, objectives and rewards.

## Phase 8 — Equipment and Inventory
Items, drops, weapons, armor, crafting and upgrades.

## Phase 9 — Pet Ecosystem
Collection, personalities, leveling, evolution, abilities, ultimates, class synergy and pet combat.

## Phase 10 — Mounts
Mount system, riding, synchronization and traversal.

## Phase 11 — Dungeons and Bosses
Dungeon framework, randomized encounters, boss phases, secret bosses and rewards.

## Phase 12 — Multiplayer
Parties, guilds, trading, optional PvP and cooperative events.

## Phase 13 — Advanced World Systems
Additional regions, world invasions, guild castles and legendary weapon quests.

## Phase 14 — Final Polish
Animation refinement, environment refinement, audio, UI, optimization and regression testing.

## Phase 15 — Release Preparation
Full testing, documentation, game configuration, marketing assets and release checklist.

Do not move to the next phase until the current phase's acceptance criteria have been met or remaining blockers have been explicitly documented.

---

# 25. TESTING AND QUALITY ASSURANCE

Testing is mandatory.

For every major system:

1. Verify expected behavior.
2. Test normal use.
3. Test invalid inputs.
4. Test failure scenarios.
5. Test multiplayer behavior where applicable.
6. Inspect performance.
7. Review security.
8. Fix discovered issues.
9. Retest after changes.
10. Update documentation.

Use Roblox Studio testing tools and test with one player and multiple simulated players where possible.

Test different classes, weapons, progression levels, pets, mounts and network conditions.

Maintain a bug tracker with severity, reproduction steps, expected behavior, actual behavior, owner and status.

A feature is complete only when its behavior has been tested. The existence of a script is not proof that the feature works.

---

# 26. ASSET AND TOOL POLICY

Use appropriate development tools such as Roblox Studio, Blender, Rojo, Git, GitHub, animation tools, image editors and audio tools.

Before installing, downloading or executing anything:

- Verify that the source is trustworthy.
- Prefer official sources.
- Check compatibility.
- Avoid unknown executables.
- Do not bypass security restrictions.
- Request permission when access or installation requires it.

Do not invent downloaded assets or claim integration that has not occurred.

If a required asset is unavailable, create a clearly documented placeholder and report what is missing.

Maintain an asset registry with asset name, type, source, license, owner, integration status and replacement notes.

---

# 27. DEFINITION OF DONE

A phase is complete only when:

- The code exists.
- The system is integrated.
- The system works in Roblox Studio.
- Expected behavior has been tested.
- Multiplayer behavior has been checked where relevant.
- Security has been reviewed.
- Performance has been considered.
- Required assets are accounted for.
- Documentation has been updated.
- Known issues are reported honestly.

Do not hide errors, fabricate test results or mark incomplete work as finished.

---

# 28. AUTONOMOUS EXECUTION RULES

Take initiative on ordinary technical decisions. Do not ask the user to approve every minor implementation detail.

Ask for approval when a decision fundamentally changes the game vision, an irreversible operation is required, external account access is needed, a paid asset or service is required, or a security-sensitive action is involved.

Inspect existing project files before changing them. Do not overwrite existing work without checking it.

Do not generate huge untested scripts. Do not create empty folders and call systems complete. Do not stop after writing documentation.

When a task is too large, divide it into smaller tasks with explicit deliverables and acceptance criteria.

---

# 29. REQUIRED REPORTING FORMAT

At the end of each phase, provide a concise report:

**Phase:**  
**Status:** Complete / Partially complete / Blocked  
**Implemented:**  
**Files created or changed:**  
**Assets created or integrated:**  
**Tests performed:**  
**Test results:**  
**Known bugs and limitations:**  
**Missing dependencies:**  
**Next recommended phase:**

Distinguish clearly between implemented, tested, planned, placeholder and blocked work.

---

# 30. FINAL DIRECTIVE — START BUILDING

Begin by inspecting the available development environment, Roblox Studio project, GitHub repository and available tools.

First produce a project audit. Identify what exists, what is missing, what tools are available and what can actually be automated.

Then establish the project architecture and begin Phase 1.

Coordinate the 15 agents where supported. Keep the Animation Director and Environment Art Director involved from the beginning.

Prioritize:

1. Animation quality.
2. Environmental beauty and consistency.
3. Responsive gameplay.
4. Reliable technical architecture.
5. Pet-system depth.
6. Multiplayer stability.
7. Security and performance.
8. Expandability.

Do not stop at a design document.

Do not claim access to Roblox Studio, GitHub or external tools unless access is actually available.

Build PROJECT AETHRON as a professional, original, expandable open-world fantasy RPG — one integrated and verified development phase at a time.

**THE OBJECTIVE IS AN ACTUAL WORKING GAME, NOT JUST A PROMPT OR A DEMO.**
