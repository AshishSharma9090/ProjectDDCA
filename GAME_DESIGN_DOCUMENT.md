# Game Design Document

**Status:** Draft 0.1 — direction established, premise and world details open.

## 1. High concept
An open-world adventure and sandbox game for first-year BTech students. Players explore a richly realized world, meet characters, uncover unusual events, compete in skill-based activities, investigate mysteries, and create useful devices. The world rewards curiosity and experimentation. DDCA knowledge becomes a practical advantage as the campaign develops.

The game must be fun even when a player is not thinking about college or coursework.

## 2. Design pillars
1. **Fun before instruction:** learning is embedded in meaningful actions, consequences, discoveries, and rewards.
2. **Curiosity-led progression:** the protagonist and player discover an interest in technology gradually.
3. **A world worth exploring:** locations, people, activities, and secrets should exist beyond the syllabus.
4. **Build, test, improve:** players make things, observe results, diagnose failures, and iterate.
5. **Multiple paths:** main story, optional missions, exploration, competitions, and creative projects coexist.
6. **Credible systems:** digital logic and computer architecture simulations must behave correctly.
7. **Social potential:** plan for shared identities, world interactions, and cooperative play without making the first prototype depend on online services.

## 3. Audience and tone
- Primary audience: university-age players, especially first-year engineering students.
- Tone: contemporary adventure, mystery, discovery, friendship, competition, and occasional high-stakes science-fiction.
- Avoid a childish classroom presentation or a game structured as a chain of exam questions.
- Avoid making every problem a household repair task. Small experiments may introduce curiosity, but the campaign needs varied and exciting stakes.

## 4. Player fantasy
“I can go anywhere, discover something strange, learn how the world works, build tools that change what I can do, and become the person capable of solving a problem nobody else can.”

## 5. Core gameplay loop
Explore → notice an opportunity or mystery → gather clues/resources → choose an approach → build, configure, investigate, or compete → test the result → experience a consequence/reward → unlock new places, tools, relationships, or missions.

Not every loop needs a DDCA concept. Some activities exist purely for exploration, story, social play, or competition.

## 6. Mission families
- **Main story:** advance the central mystery and character relationships.
- **DDCA missions:** introduce and apply syllabus concepts through believable world problems.
- **Exploration missions:** discover locations, people, collectibles, lore, and hidden routes.
- **Side missions:** character stories, favors, rivalries, deliveries, investigations, and local events.
- **Challenges / projects:** races, time trials, obstacle courses, competitions, gadget builds, and optional mastery tasks.

A topic may be taught through several missions. A mission may combine multiple related concepts where that makes sense. The mission database will track syllabus coverage separately from story progression.

## 7. Learning design
For each official syllabus topic, plan an appropriate combination of:
- First encounter / intuition
- Clear explanation when the player needs it
- Guided practical experience
- Independent application in a new context
- Mastery challenge
- Verification or evidence of understanding

Do not force all six stages into every topic if the learning objective does not need them. Preserve official module and topic order in the syllabus mapping. Keep the player-facing presentation diegetic where practical: devices, tools, characters, environmental feedback, and interactive systems.

## 8. Progression
Track two separate forms of progress:
- **Story/world progress:** relationships, access, reputation, equipment, locations, and narrative discoveries.
- **DDCA competence:** undiscovered, introduced, practiced, and mastered.

A player should not be blocked from all enjoyable content simply because they have not mastered a course concept. Use alternate routes or optional depth where pedagogically sound.

## 9. World and systems (provisional)
Potential systems include exploration, traversal, day/night, weather, inventory, money, crafting, customization, transport, NPC schedules, relationships, competitions, and light survival elements. These are candidates, not commitments.

Survival should add atmosphere and decisions, not become repetitive meter maintenance. Hunger and energy systems should be omitted unless playtesting proves they add fun.

## 10. Multiplayer direction
Plan for multiplayer from the beginning at the architecture and data-model level. Implement in stages:
1. Strong solo foundation.
2. Asynchronous records, leaderboards, and time trials.
3. Small-group cooperative activities.
4. Shared missions and collaborative construction.
5. Larger social spaces only if performance, cost, and testing justify them.

Do not promise a massive persistent online world. A $0-first project must avoid depending on paid hosting or proprietary paid services.

## 11. Endgame concept
The late-game spaceship processor emergency is a long-term payoff. The player assembles and validates an actual RV32I processor using the game's digital building system. The processor must pass defined architectural tests before installation. The ship then uses it to restore essential systems and complete the journey.

## 12. First vertical slice
The first slice should prove the game is enjoyable and technically credible with a very small scope:
- One compact, visually polished explorable location.
- One controllable player character and camera.
- A few interactive objects and one memorable NPC encounter.
- One short mission with a clear beginning, choice/action, and payoff.
- One functional gadget or digital-logic interaction backed by a real simulation.
- Basic save/load for slice progress.
- Performance profiling on the actual target PC.

## 13. Out of scope until validated
- A huge seamless open world.
- Dozens of fully voiced characters.
- Large-scale MMO networking.
- Hundreds of finished missions.
- A complete processor-building campaign before the basic interaction loop is fun.
- Any claim of AAA production quality.

## 14. Success criteria
A first-year student who is not currently studying DDCA should still want to explore and finish the slice. A student who knows DDCA should recognize that the relevant system behaves correctly. A beginner should be able to understand the interaction through play, not external lectures.
