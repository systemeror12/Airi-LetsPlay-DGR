# Glossary

Words this project uses, in tickets, docs, tests, and code.

**Owner**:
The person whose PC, Steam account, and AIRI are used.
_Avoid_: user, player

**AIRI**:
The AI companion who plays the game. She runs in her own app, outside this repo.
_Avoid_: the bot, the model

**Femme**:
The demon bartender AIRI plays against.
_Avoid_: dealer, enemy, bartender

**Match**:
A series of turns that ends when AIRI or Femme busts alone.
_Avoid_: game, round, showdown

**Turn**:
One pass through the table: bottles, shuffle, cards, glass, drink.
_Avoid_: round

**Line-up**:
The three bottles shown before the shuffle.
_Avoid_: tray, bottles offered

**Strength**:
How much a drink adds to the meter of whoever drinks it. Water is minus 3.
_Avoid_: ABV, alcohol

**Meter**:
How drunk AIRI or Femme is now.
_Avoid_: intoxication, alcohol level

**Limit**:
The number at which a meter busts. Reaching it exactly counts.
_Avoid_: maximum, max

**Room**:
Limit minus meter. A glass is safe only when its strength is below the room.

**Bust**:
A meter reaching its limit. If both bust on one turn, the turn is a draw and is replayed.
_Avoid_: puke, lose

**Overkill**:
A bust that goes 10 or more over the limit.

**Card**:
A trick AIRI holds and may play after the shuffle. It needs a minimum meter, which is not spent.
_Avoid_: skill, trick, item

**Femme's rule**:
A rule change Femme proposes. AIRI accepts it or pays to change it.
_Avoid_: modifier, deception

**Legal move**:
Something the game lets AIRI do at this moment.
_Avoid_: action, option

**Pick**:
The legal move AIRI chose. In phase 1 the owner may still make a different one.
_Avoid_: suggestion, recommendation

**Safe move**:
The legal move our code plays when AIRI gives no usable answer in time.
_Avoid_: fallback, default move

**Lesson**:
A short note AIRI writes after a match and is shown in later ones. It is advice, never a rule.
_Avoid_: memory, training

**Table reading**:
What the eyes read from the screen at one moment. A value that can't be read is marked unknown.
_Avoid_: state, snapshot

**Eyes**:
The part that finds the game window and reads the screen.

**Hands**:
The part that presses buttons in the game.

**Brain**:
The part that knows the rules, asks AIRI, and runs the match.

**Stop key**:
The key that ends all input at once, whatever window has focus.
_Avoid_: kill switch, panic button

**Practice table**:
A pretend table with made-up numbers, for running matches without the game.
_Avoid_: simulator, mock

**Phase 1**:
AIRI picks and the owner presses the buttons.
_Avoid_: assist mode, co-pilot

**Phase 2**:
AIRI presses the buttons herself, through live play.

**Live play**:
Our program sending input to the real game. It happens only in phase 2.
