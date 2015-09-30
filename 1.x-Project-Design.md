# EncryptedOrangeTurtles

## System parts

* Client (Android app)
* Game Service (.NET (C#) or Java (Scala, Java) or Python)
* Persistence Layer (SQLite or MySQL)

## Client

0 -- Clients are able to create/join games.

joinGame()

returns game_id.

1 -- Clients are constantly polling Game Service for state update.

getGameState(game_id)

returns table_state AND last_step (AND active_player -- can be retrieved from last_step)

2 -- Clients can make steps by making requests.

makeStep(game_id, from_cell, to_cell)

## Game Service

Handles all game logic (checkers rules)

**MARK FIGURES BELONGING TO A PLAYER**

1 -- Whenever a game is created, we store in database:

* randomly generated unique game id

* participants = [creator]

* state = NOT_STARTED

* active_player = creator

2 -- Whenever a player joins a game, we update game in db:

* participants = [creator, joiningPlayer]

* state = IN_PROGRESS

3 -- Whenever a player makes a step(turn), we update in db:

* save the turn (from, to, player)

* ??(state = IS_OVER)

* active_player

## Persistence Layer

Tables:

Games - Stores all games in their different states

Participants? - Stores mapping of participants to games

Steps/Turns - Stored ordered steps made in game (including player)

Stats - Stores game statistics per user