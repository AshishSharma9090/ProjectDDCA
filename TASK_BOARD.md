# Task Board

Keep tasks small, assign an owner, and define evidence of completion. Status values: Backlog, Ready, In Progress, Review, Blocked, Done.

## Foundation
| ID | Task | Owner | Status | Acceptance evidence |
|---|---|---|---|---|
| FND-01 | Add official first-semester DDCA syllabus PDF | Project Director | Blocked | PDF available and module/topic order extracted |
| FND-02 | Confirm world setting and central story direction | Project Director + ChatGPT | Ready | Decision recorded in DECISIONS.md |
| FND-03 | Record PC specifications and target hardware | Project Director | Ready | CPU, GPU, RAM, storage, OS recorded |
| FND-04 | Define vertical-slice experience and scope | ChatGPT + Project Director | Backlog | One-page scope with measurable acceptance criteria |
| FND-05 | Confirm UE5 version and project template | Gemini + Project Director | Blocked | Compatibility and hardware rationale recorded |
| FND-06 | Define coding conventions and module boundaries | Gemini | Backlog | Short technical standard committed |
| FND-07 | Establish review and branch workflow | Project Director + all collaborators | Ready | Branch naming and PR review rules documented |

## Game design
| ID | Task | Owner | Status | Acceptance evidence |
|---|---|---|---|---|
| GD-01 | Create world-setting alternatives and recommendation | ChatGPT | In Progress | Approved world direction |
| GD-02 | Draft protagonist arc and supporting cast | ChatGPT | Backlog | Character bible approved |
| GD-03 | Build mission taxonomy and database schema | ChatGPT | In Progress | CSV schema accepted |
| GD-04 | Map official syllabus topics to mission chains | ChatGPT + Project Director | Blocked | Every official topic mapped in order |
| GD-05 | Define first playable mission | ChatGPT + Project Director | Backlog | Mission brief and acceptance tests |

## Technical foundation
| ID | Task | Owner | Status | Acceptance evidence |
|---|---|---|---|---|
| TECH-01 | Create UE5 project and verify clean build | Project Director + Gemini | Blocked | Project opens and builds on target PC |
| TECH-02 | Prototype player movement and camera | Gemini | Backlog | Playable test map |
| TECH-03 | Prototype one interactive object | Gemini | Backlog | Interaction works in packaged or editor build |
| TECH-04 | Design digital circuit graph and pin model | Gemini | Backlog | Reviewed interface specification |
| TECH-05 | Implement and test one simple gate in isolated C++ | Gemini | Backlog | Unit tests pass independently of UE |
| TECH-06 | Connect one simulated gate to 3D visual feedback | Gemini | Backlog | Visual state follows solver output |
| TECH-07 | Establish automated test workflow | Gemini + Claude | Backlog | Repeatable test command and results |

## Review and collaboration
| ID | Task | Owner | Status | Acceptance evidence |
|---|---|---|---|---|
| COL-01 | Define shared handoff format for AI collaborators | Project Director + ChatGPT | Ready | PROJECT_STATE.md updated after each milestone |
| COL-02 | Define Claude audit checklist | Claude + Gemini | Backlog | Checklist covers correctness, safety, tests, and performance |
| COL-03 | Confirm Gemini GitHub MCP connection locally | Project Director | Ready | `/mcp list` reports GitHub connected |

## Rules
- Do not start large implementation before interfaces and acceptance criteria are reviewed.
- Keep unrelated work on separate branches.
- Gemini implementation changes should be reviewed by Claude for high-risk systems.
- ChatGPT maintains design documents and mission content.
- The project director decides merges and performs UE editor builds/playtests.
- A task is Done only when its acceptance evidence exists.
