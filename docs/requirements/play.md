# Requirements: AIRI plays a match

Mode: elicited · Updated: 2026-12-24 · Process: [Play a match](../process/play-a-match.md)

Status: drafted by an agent from the owner's four goals, seven research reports, and one match the owner recorded. "Agent's choice" marks an answer the owner has not confirmed; the owner reviews those in the issue tracker.

## Phases

- **Phase 1:** AIRI picks and the owner presses the buttons. The program sends nothing to the game. See [ADR 0005](../adr/0005-owner-presses-first.md).
- **Phase 2:** AIRI presses the buttons herself. It starts only after D10 is answered.

A requirement marked **Phase 2** below doesn't apply to phase 1. Every other requirement applies to both.

## Business

### BR-001 · AIRI plays a whole match herself
Phase 2 reaches this in full. In phase 1 she makes the choices and the owner presses.
Parent: none · Actor: Owner · Source: owner's goal 1

### BR-002 · AIRI reacts to her own turns
Parent: none · Actor: Owner · Source: owner's goal 2

### BR-003 · AIRI controls the game on a Hyprland desktop, safely
Parent: none · Actor: Owner · Source: owner's goal 3

### BR-004 · AIRI understands the game well enough to choose sensibly
Parent: none · Actor: Owner · Source: owner's goal 4

### BR-005 · The project stays open source, fair, and clearly fan work
Parent: none · Actor: Owner · Source: owner's request; publisher's fan guidelines

## Functional

### FR-001 · See only the game window
Parent: BR-003 · Actor: Eyes · Process: T2 · Source: research 3
**Rule:** The eyes capture the game window and nothing else on the desktop.
- Given another window covers the game, when the eyes look, then the picture shows the game and not the other window.
- Given the game is not running, when the eyes look, then they report "no game window".

### FR-002 · Read the table
Parent: BR-001 · Actor: Eyes · Process: T2 · Source: research 1 and 4
**Rule:** The eyes read both meters and limits, the line-up, coins, prices, the hand, revealed glasses, and Femme's rule. A value they can't read is marked unknown.
- Given a line-up whose three strengths don't add up to the Base Score on screen, when the eyes read it, then the strengths are marked unknown.

### FR-003 · Know the step and wait for a settled screen
Parent: BR-001 · Actor: Eyes · Process: T2 · Source: research 4
**Rule:** The step comes from the buttons on screen. A reading counts only when the game is waiting for a choice, the buttons are in their final place, and three looks over at least 300 milliseconds agree.
- Given Femme's animation is still moving, when the game waits for a choice and three looks agree, then the reading counts.
- Given an old number stands still for a second while the game is not waiting for a choice, when the eyes look, then the number does not count.

### FR-004 · List legal moves with their risk
Parent: BR-004 · Actor: Brain · Process: T3 · Source: research 1
**Rule:** Code lists every legal move with AIRI's chance to bust and Femme's chance to bust.
- Given a meter of 10, a limit of 15, a line-up of 1, 5, 5, and no card, when the brain lists the glasses, then each shows a 2 in 3 chance that AIRI busts.

### FR-005 · AIRI picks the move
Parent: BR-001 · Actor: AIRI · Process: T4 · Source: research 5, ADR 0002
**Rule:** AIRI's own chat model picks one legal move. A pick that is not on the current list is refused.
- Given a pick meant for an earlier turn, when it arrives, then it is ignored.

### FR-006 · Play a safe move when there is no usable answer
Parent: BR-001 · Actor: Brain · Process: E1 · Source: agent's choice
**Rule:** When the deadline passes, the brain plays the safe move. In phase 1 it shows the safe move as a suggestion that is not AIRI's.
- Given AIRI never answers, when the deadline passes, then the match continues and the log says the safe move was used.
- Given five safe moves in a row, when the fifth is done, then the match pauses and says AIRI isn't answering. The five is a setting.

### FR-007 · Make the move and check it worked
**Phase 2.** In phase 1, the same check tells which move the owner made (FR-016).
Parent: BR-003 · Actor: Hands · Process: T5, T6 · Source: research 3 and 4
**Rule:** Every move is checked on screen before the next one. A move with no visible effect is never repeated blindly.
- Given a paid bottle change, when it is made, then the coins fall by the price shown.

### FR-008 · Say one short line with each choice
Parent: BR-002 · Actor: AIRI · Process: T4 · Source: owner's goal 2; length is the agent's choice
**Rule:** AIRI says at most one short sentence per decision, and may stay silent.
- Given her last three lines, when she is asked for a new one, then she is shown them and asked not to repeat them.

### FR-009 · React to big moments
Parent: BR-002 · Actor: AIRI · Process: T7 · Source: research 1
**Rule:** AIRI may add one reaction per turn for a big moment: the end of a match, a lost life, a surprise result, a close call, a big jump, a giant glass, little room left, two rules offered at once, or a card that ends the card step. An old reaction is dropped.
- Given the next turn has started, when a reaction has not been sent yet, then it is not sent.

### FR-010 · Stop key
**Phase 2.**
Parent: BR-003 · Actor: Owner · Process: E3 · Source: research 3
**Rule:** One key stops all input at once, whatever window has focus, and input stays off until the owner restarts.
- Given a button is held, when the owner presses the stop key, then the button is released.

### FR-011 · Pause when unsure
Parent: BR-003 · Actor: Brain · Process: E2 · Source: agent's choice
**Rule:** When the screen can't be read or a move had no effect, the program pauses and says why.
- Given an unknown screen for 20 seconds, when the time is up, then no button is pressed and the owner sees the reason.

### FR-012 · Keep a match log
Parent: BR-001 · Actor: Brain · Process: T3 to T7 · Source: ADR 0002
**Rule:** Each turn records the table reading, the moves offered, who chose, the result, the two glasses Femme could take, which of them showed a number, and which one she took.
- Given a finished match, when the owner opens the log, then it shows how many moves were AIRI's and how many were safe moves.

### FR-013 · Practise without the game
Parent: BR-004 · Actor: Owner · Process: T3, T4 · Source: agent's choice
**Rule:** The owner can run a match with the real AIRI at a practice table, with the game closed.
- Given the game is not installed, when the owner starts practice, then AIRI plays and talks through a match.

### FR-014 · Check the setup and back up the save
**Phase 2.**
Parent: BR-003 · Actor: Brain · Process: T1 · Source: research 1 and 3
**Rule:** Live play starts only when every check passes and the save file has been copied.
- Given the stop key is not set up, when the owner starts live play, then it refuses and says how to fix it.

### FR-015 · Learn from past matches
Parent: BR-004 · Actor: AIRI, Brain · Process: T8 · Source: owner's request, 2026-12-24; the limits are the agent's choice
**Rule:** After a match, AIRI may save up to three short lessons, and later choices show her at most five. A lesson is advice: it never changes the legal moves or their risk. The brain also collects evidence for open questions about the game, and only a person changes a rule.
- Given the owner deleted a lesson, when the next match starts, then AIRI is not shown it.
- Given three real matches gave the same answer to an open question, when the owner opens the summary, then it says "ready to confirm" and no rule has changed.
- Given a practice match, when it ends, then it adds no evidence.

### FR-016 · AIRI picks, the owner presses
Parent: BR-001 · Actor: Owner, Eyes · Process: T5, T6 · Source: owner's decision, 2026-12-24
**Rule:** In phase 1, the program shows AIRI's pick, sends no input to the game, and sees from the screen which move the owner made. A move it can't recognise is marked unknown.
- Given AIRI picked glass 2, when the owner drinks glass 3, then the match goes on with glass 3 and AIRI is told.
- Given a free bottle change brings back the same three bottles, when it is made, then the change is still recognised.

### FR-017 · Keep phase 1 matches as data for phase 2
Parent: BR-004 · Actor: Brain · Process: T3 to T7 · Source: owner's decision, 2026-12-24
**Rule:** For each choice in a real match, the program saves a picture of the game window, the table reading, the legal moves with their risk, AIRI's pick, the owner's move, and the result. AIRI's pick and the owner's move are kept apart.
- Given the owner pressed something other than AIRI's pick, when the match is saved, then both are in the record and only the pick counts as AIRI's.
- Given the owner turned pictures off, when a match is saved, then everything except the pictures is saved.

## Non-functional

### NFR-001 · Fair play
Parent: BR-005 · Source: research 1
**Rule:** AIRI knows only what a person at the screen could know. The program never reads the game's memory, files, or save contents. It ignores everything between Lock In and the card or glass screen, and a glass is known only when its number shows after that.
- Given a glass has not been revealed, when AIRI is asked to choose, then nothing sent to her says what is in it.

### NFR-002 · The game stays unmodified
Parent: BR-005 · Source: publisher's fan guidelines, ADR 0001
**Rule:** The project installs nothing into the game and changes none of its files.
- Given live play has run, when the game folder is compared with before, then it is identical.

### NFR-003 · Environment
Parent: BR-003 · Source: research 3 and 7
**Rule:** The program runs on Arch-based Linux with Hyprland 0.57 or later, on both target machines: a desktop with a 1920x1080 screen and a laptop with a 1920x1200 screen. The game window is 1920x1080 on both.
- Given the laptop's taller screen, when the eyes read the table, then the same screen regions work.

### NFR-004 · No extra load on the graphics card
Parent: system-wide · Source: research 4 and 7
**Rule:** Reading the screen uses the CPU only, because the game and AIRI's avatar need the graphics card.

### NFR-005 · Input never sticks
**Phase 2.**
Parent: FR-010 · Source: research 3
**Rule:** If the brain goes silent, the hands release everything within 250 milliseconds.

### NFR-006 · Secrets
Parent: BR-005 · Source: research 5
**Rule:** AIRI's connection token lives in a git-ignored local file and never appears in a log or an error.

### NFR-007 · Nothing of the game in the repo
Parent: BR-005 · Source: publisher's fan guidelines, research 6
**Rule:** No game files, screenshots, recordings, copied text, saves, or trained models are committed. Tests use pictures we draw ourselves.

### NFR-008 · Local data
Parent: FR-012 · Source: agent's choice
**Rule:** Logs, recordings, and save backups stay on the owner's PC in a git-ignored folder. Only the owner deletes them.

## Decisions

- **D1 (Triage):** Does the owner accept the platform's and the publisher's terms for live play?
  - **Resolved:** By the owner on 2026-12-24. Phase 1 comes first: AIRI picks and the owner presses, so there is no live play. Live play is phase 2 and waits for D10.
- **D2 (Research):** Which kind of input works on every match screen?
  - ➡️ Test the virtual controller first, then Hyprland's send-key command.
- **D3 (Research):** What do the real screens look like, and in what order do they come?
  - **Resolved:** By the match the owner recorded on 2026-12-24. Femme's rule comes before the line-up, then cards, then glasses. The measurements stay on the owner's PC (NFR-007).
- **D10 (Triage):** Which platform account does live play use, and does the owner accept the risk to it?
  - ➡️ Nothing in phase 2 is built until the owner answers.
