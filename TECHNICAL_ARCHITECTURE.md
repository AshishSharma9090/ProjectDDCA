# Technical Architecture

**Status:** Initial architecture principles. No engine project or code interfaces have been approved yet.

## 1. Proposed technology
- Engine: Unreal Engine 5.
- Gameplay: C++ for reusable systems and performance-sensitive logic; Blueprints for level scripting, tuning, and presentation.
- 3D authoring: Blender.
- Version control: Git + private GitHub repository.
- Multiplayer: design-ready data and ownership boundaries first; choose a concrete networking approach after the vertical slice and hardware/network constraints are known.
- Budget: prioritize tools and workflows that can be used at $0.

Exact UE version, plugins, render path, and project template are pending PC specification and compatibility checks.

## 2. Architectural boundaries
Keep these systems separate:

### A. Game presentation layer
Unreal actors, components, UI, animations, sounds, VFX, level streaming, camera, and interaction feedback.

### B. Digital simulation layer
A deterministic, testable C++ library or module that models digital components and their behavior independently of Unreal rendering and physics.

### C. Mission and progression layer
Mission definitions, objective state, rewards, unlocks, story state, and separate DDCA competence state.

### D. Persistence layer
Versioned save data for player state, mission progress, inventory, settings, and relevant construction projects.

### E. Multiplayer boundary
Explicit authority/ownership rules for player actions, mission state, shared constructions, and synchronized simulation. Do not let UI or cosmetic actors become the authority for shared game state.

## 3. Digital logic simulation
Represent a circuit as a graph:
- Components have typed input and output pins.
- Connections link output pins to input pins.
- Component definitions describe behavior and state.
- The solver computes logical values.
- Unreal visuals display the solver's state; they do not calculate it.

Use event-driven propagation where practical rather than reevaluating every component every frame. Define deterministic handling for cycles, invalid connections, and propagation limits. Sequential components require explicit clock/state semantics.

## 4. Component model
Initial reusable component families may include:
- Input/output pins, switches, indicators, and wires.
- NOT, AND, OR, XOR, NAND, and NOR gates.
- Multiplexers, decoders, encoders, and adders.
- Latches, flip-flops, registers, and counters.
- Register files, ALU elements, memory, and control/datapath building blocks.

This is a candidate library, not a syllabus map. Final learning sequence must follow the official DDCA syllabus.

## 5. 3D diagram-to-world pipeline
1. Interpret the source diagram and identify symbols, components, pins, and connections.
2. Create reusable component meshes in Blender.
3. Author readable materials and labels (for example copper, silicon, glass, metal, plastic, and emissive indicators).
4. Import assets into Unreal and add collision, placement, interaction, animation, audio, and effects.
5. Connect visual components and animated signal paths to the simulation model.
6. Validate the simulation against truth tables, state-transition tests, or architectural tests.

The physics engine handles physical objects, placement, collisions, cables, doors, tools, and mechanical interactions. It must not be used to compute digital logic.

## 6. Processor simulation direction
The endgame target is a functional RISC-V RV32I base integer processor, subject to a detailed architecture specification and test plan. The design should define:
- 32-bit architectural state and program counter.
- 32 integer registers, with x0 hardwired to zero.
- Instruction decoding and control.
- ALU operations.
- Fetch/decode/execute/memory/writeback behavior.
- Loads, stores, branches, jumps, and immediate operations required by RV32I.
- Memory model and alignment behavior.
- Architectural test programs and expected results.

A single-cycle implementation may be easier to validate first than a pipelined design. Pipeline hazards, caches, and advanced microarchitecture should not be added merely for spectacle. Confirm the exact required ISA behavior against the official RISC-V specification before implementation.

## 7. Testing strategy
- Unit tests for each logic component.
- Truth-table tests for combinational components.
- State-transition tests for sequential components.
- Circuit-level integration tests.
- Determinism and malformed-graph tests.
- Processor instruction tests and architectural compliance tests.
- Unreal integration tests for visual synchronization and interaction.
- Save/load compatibility tests.
- Multiplayer authority and desynchronization tests when networking is introduced.

## 8. Multiplayer readiness
Model stable player IDs, server-authoritative state changes, ownership of interactable objects, mission instance IDs, and versioned shared-construction data. Keep deterministic simulation logic independent from replication transport. Do not build an online service dependency before cost and deployment have been assessed.

## 9. Performance principles
- Profile on the actual target hardware early.
- Prefer stable frame pacing; target 60 FPS only where hardware permits.
- Use level streaming, LODs, culling, sensible texture budgets, instancing, and asynchronous loading where appropriate.
- Avoid enabling expensive rendering features by default without profiling.
- Avoid per-frame work for systems that can be event-driven.
- Establish budgets for NPC count, physics actors, draw calls, memory, and shader complexity.

## 10. Repository layout proposal
```
ProjectDDCA/
  Docs/
    PROJECT_STATE.md
    GAME_DESIGN_DOCUMENT.md
    TECHNICAL_ARCHITECTURE.md
    WORLD_DESIGN.md
    CHARACTER_BIBLE.md
    TASK_BOARD.md
    DECISIONS.md
    MISSION_DATABASE.csv
  Source/                 # Unreal C++ modules (later)
  Content/                # Unreal assets and Blueprints (later)
  Tests/                  # Simulation and gameplay tests (later)
  Tools/                  # Optional authoring/import scripts (later)
```

The initial documents are kept at the repository root for easy discovery. Move them into `Docs/` only after agreeing on the repository layout.
