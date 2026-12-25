# Play a match

Trigger: the owner starts a match at the bar · Outcome: the match has a result and AIRI has talked about it · Mode: elicited from the owner's goals, with research · Updated: 2026-12-24

Status: drafted by an agent. The owner reviews it in the issue tracker.

## Actors

| Actor | Person or system | Source |
| --- | --- | --- |
| Owner | Person | owner's goals |
| AIRI | System, her own app | owner's goals |
| Femme | The game | game rules |
| Eyes, Brain, Hands | Systems in this repo | ADR 0001 to 0004 |

## As-is

The owner plays alone. AIRI can't see the game, touch it, or follow what happens.

| Step | Does | Actor | System of record | Hands off to |
| --- | --- | --- | --- | --- |
| A1 | Starts the match and plays every turn | Owner | the game | Femme, a chosen glass |
| A2 | Tells AIRI about it by chat, if at all | Owner | AIRI's chat | AIRI, a message |

## To-be

In phase 1 the owner makes the move at T5, and the program only watches. In phase 2 the hands make it. Everything else is the same.

```mermaid
flowchart LR
  T1[T1 Start checks] --> T2[T2 Read the table]
  T2 --> T3[T3 List legal moves and risk]
  T3 --> T4[T4 AIRI picks and speaks]
  T4 --> T5[T5 Make the move]
  T5 --> T6[T6 See what happened]
  T6 --> T2
  T6 --> T7[T7 Result and reaction]
  T7 --> T8[T8 Keep lessons]
  T4 -. no usable answer .-> E1[E1 Safe move]
  E1 --> T5
  T2 -. can't read .-> E2[E2 Pause and tell the owner]
  T6 -. nothing changed .-> E2
  T5 -. phase 2: stop key .-> E3[E3 All input released]
```

| Step | Does | Actor | System of record | Hands off to |
| --- | --- | --- | --- | --- |
| T1 | Checks that the game window and AIRI are there. In phase 2, also checks the hands and backs up the save | Brain | backup folder | Eyes, start signal |
| T2 | Reads the table when the screen has settled | Eyes | table reading | Brain, table reading |
| T3 | Works out legal moves and the risk of each | Brain | match log | AIRI, the list |
| T4 | Picks one move and says one short line | AIRI | match log | Brain, the pick |
| T5 | Makes the move | Phase 1: Owner. Phase 2: Hands | the game | Femme, the move |
| T6 | Reads again and sees which move was made. In phase 2, also checks that it is the expected one | Eyes, Brain | match log | Brain, the move or "unknown" |
| T7 | Reports the result and reacts | AIRI | match log | Owner |
| T8 | Saves up to three short lessons for later matches | AIRI, Brain | lessons file | AIRI, at the next T4 |

| Exception | At step | When | Then |
| --- | --- | --- | --- |
| E1 | T4 | AIRI is late, silent, or picks something not on the list | Ask once more if time is left, then play the safe move |
| E2 | T2, T6 | The screen can't be read, or a move had no effect | Read again, then pause and tell the owner. Never press blindly |
| E3 | any, phase 2 | The stop key, a closed game window, or a silent brain | Hands release everything and stay stopped until the owner restarts |
| E4 | T4 | AIRI's app is not reachable | The match continues on safe moves, silently, and reconnects in the background. After five safe moves in a row it pauses and tells the owner |

## Gaps

| Gap | As-is | To-be | Change |
| --- | --- | --- | --- |
| G1 | none | T2 | AIRI's side can see the table |
| G2 | A1 | T3, T4 | AIRI chooses instead of the owner |
| G3 | A1 | T5, T6 | The program sees each move. In phase 2 it also presses the buttons |
| G4 | A2 | T4, T7 | AIRI speaks about turns as they happen |
| G5 | none | T1, E3 | Start checks and a stop key |
| G6 | none | T8 | AIRI keeps lessons between matches |

## Unknowns

| Element | Question |
| --- | --- |
| T2 | Is there any time limit in a turn? None showed in 18 seconds on one screen |
| T2 | What do the screens after a win, a loss, and a draw look like? |
| T5 | Phase 2: can a controller reach every button in a match? |
