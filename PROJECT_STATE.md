# Project State

> Living handoff document. Update this before and after substantial work so ChatGPT, Gemini, Claude, and the project director share the same project facts.

## Project identity
- Repository: `AshishSharma9090/ProjectDDCA`
- Working title: **PROJECT DDCA** (final game title not decided)
- Genre direction: open-world adventure + sandbox + social multiplayer.
- Engine direction: Unreal Engine 5, using C++ and Blueprints.
- Budget principle: $0-first; free/open-source tools and free tiers. Disclose optional costs before proposing them.
- Primary audience: first-year BTech students, while remaining enjoyable to players who are not interested in coursework.

## Vision
Create a compelling, cinematic, exploration-driven game in which the player discovers, experiments, competes, investigates mysteries, builds gadgets, and gradually becomes capable of solving increasingly sophisticated problems. Digital Design and Computer Architecture (DDCA) concepts should become useful world mechanics and practical skills—not a sequence of textbook quizzes.

## Agreed direction
1. The world should feel explorable and alive, with a connected campaign and many optional activities.
2. Main story, DDCA learning missions, exploration, side missions, and challenges are distinct mission categories.
3. The protagonist begins as an ordinary person, not a technology-obsessed genius. Curiosity develops through events.
4. The damaged-processor spaceship scenario is a distant endgame, not the opening premise.
5. Multiplayer matters to the vision and must influence architecture early, but implementation can be staged after a strong single-player foundation.
6. Build a small, polished vertical slice before expanding the world.
7. Treat the official DDCA syllabus as the authority for coverage and module order. Do not invent syllabus topics.

## Endgame concept (provisional)
A late-game spaceship emergency leaves the ship's computing system unusable. The player must construct and validate a real RV32I RISC-V processor from foundational digital building blocks, install it, restore the ship, and complete the journey. The implementation must have genuine architectural behavior and tests; it must not be a decorative mock-up.

## Current status
- [x] Private GitHub repository created and verified.
- [x] Initial project documentation branch created.
- [ ] Official DDCA syllabus PDF received and extracted.
- [ ] World setting and story premise approved.
- [ ] Player hardware / PC specifications recorded.
- [ ] Vertical-slice scope and acceptance criteria approved.
- [ ] UE5 project initialized.
- [ ] First playable prototype built and tested.

## Critical unknowns
- Official DDCA syllabus PDF and exact module/topic order.
- PC specifications: CPU, GPU, RAM, available SSD/HDD space.
- World identity: present-day realistic setting with hidden discoveries, or near-future setting with more visible advanced technology.
- Desired camera and movement style.
- Multiplayer scale and networking constraints.
- Target minimum PC hardware.

## Immediate next actions
1. Add the official DDCA syllabus PDF to the project conversation or repository.
2. Decide the world setting before locking the story and mission list.
3. Share PC specifications before choosing rendering settings and performance targets.
4. Define a vertical slice with a measurable playable outcome.
5. Keep implementation work on feature branches and merge only after review.

## Working rules
- The project director makes final scope and merge decisions.
- GitHub is the source of truth for durable project decisions and handoffs.
- Agree interfaces and acceptance tests before parallel coding.
- Never claim syllabus coverage without mapping it to the official syllabus.
- Prefer playable evidence over design promises.
- Record assumptions as assumptions; do not silently turn them into facts.
