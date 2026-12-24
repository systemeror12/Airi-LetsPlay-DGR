# Tech stack

Mode: new · Legacy: none · Updated: 2026-12-24

Status: drafted by an agent. Versions were read from npm, PyPI, and nodejs.org on 2026-12-24.

## Layers

| Layer | Choice | Version | Hard drivers | Weighed drivers | ADR |
| --- | --- | --- | --- | --- | --- |
| Hosting | The owner's own PCs, no server | n/a | NFR-003, NFR-008 | | none |
| Brain | TypeScript on Node.js | Node 26 LTS | none | AIRI's library is TypeScript | [0004](adr/0004-two-programs.md) |
| Body (eyes and hands) | Python, managed with uv | 3.14 | NFR-004 | best controller and text-reading libraries | [0004](adr/0004-two-programs.md) |
| Screen capture | `grim -T`, one window | installed with Hyprland tools | FR-001 | no picture of other apps | [0001](adr/0001-read-the-screen-not-the-game.md) |
| Screen reading | RapidOCR on fixed regions, CPU. The big drawn numbers above bottles and glasses are matched by digit shape instead | 3.10 | NFR-001, NFR-004 | Apache-2.0, no labelling. In a trial, RapidOCR misread 42 of 312 drawn numbers and shape matching misread none | [0001](adr/0001-read-the-screen-not-the-game.md) |
| Input, phase 2 only | Virtual controller through python-evdev (provisional, D1) | 2.0 | NFR-005 | BSD-3-Clause, no root needed | [0003](adr/0003-virtual-controller-first.md) |
| AIRI link | `@proj-airi/server-sdk`, exact version | 0.17.0 | NFR-006 | MIT, matches the owner's AIRI | [0002](adr/0002-airi-picks-from-our-list.md) |
| Tests | Vitest and pytest | current | NFR-007 | | none |
| Licence | MIT | n/a | BR-005 | same as AIRI | none |

## Candidates

| Layer | Not chosen | Why |
| --- | --- | --- |
| Seeing the game | A mod through a mod loader | Fails NFR-002 |
| Seeing the game | A local vision model | Fails NFR-004 |
| Seeing the game | A hosted vision model | Sends pictures to a third party and can invent numbers |
| Input | Virtual mouse and keyboard, ydotool | Share the owner's pointer and focus |
| Input | libei through the desktop portal | Not offered by Hyprland's portal today |
| Input library | `uinput` on npm | Abandoned |
| Choosing moves | A rules engine alone | AIRI would not be the one playing |

## Decisions

- **D1 (Research):** Does the game accept the virtual controller on every match screen? (FR-007)
  - ➡️ In phase 2, press each button in a live match with the owner watching.
