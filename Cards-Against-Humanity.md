# Cards Against Humanity

This plugin plays the popular party game Cards Against Humanity over IRC


## Commands

### Public Commands
* **!start #** - Start a new game. Optional parameter can by used to set a point limit for the game (e.g. `!start 10` to play until one player has 10 points.)
* **!stop** - Stop the currently running game.
* **!pause** - Pause the currently running game.
* **!resume** - Resume a paused game.
* **!join** - Join to the currently running game.
* **!j** - Alias for join command.
* **!quit** - Quit from the game.
* **!q** - alias for quit.
* **!cards** - Show the cards you have in your hand.
* **!cah # (#)** - Depending on the context this command will either play cards from your hand, or if you are the czar, will pick the winner at the end of a round
* **!points** - Show players' *awesome points* in the current game.
* **!list** - List players in the current game.
* **!players** - Alias for !list command
* **!status** - Show current status of the game. Output depends on the state of the game (e.g. when waiting for players to play, you can check who hasn't played yet)
* **!discard (#)** - Discard cards once per round, at the cost of one awesome point. You can either provide no arugments to get an entirely new hand, or you can provide indices to only discard those cards. You must have at least one awesome point to discard cards.

### Private Commands
* **!cah # (#)** - Play a card from your hand

All of these commands are case insensitive and are trimmed for whitespace so "!start" and "    !StaRt" will work the same

## Playing

### Staring a new game

To start a new game you can do use any of the following commands

* !start
* !join
* !j

An optional number can be passed with these commands that will set the point limit for the game.

### Playing Cards

When a round begins if you are not the Card Czar, you will be sent your cards in a PM. Each card will be prefixed with the index in your hand. To play a card, you can either use the following command in the channel, or in PM:

* !cah 2

Where 2 is the index of the card you want to play. If you are required to play 2 or more white cards you can do so by simply providing the extra indexes. For instance:

* !cah 0 1 2

### Selecting A Winner

After all players have selected their cards for the round, it will be the Card Czar's duty to select the winner or the round. Each answer will be shown in the channel, and will have an index prefixed to the full text of each players answer. To select a winner, simply use the following command in the channel:

* !cah 4

Where 4 is the index of the most amusing/funny/disturbing/politically incorrect answer.

### Discarding Cards

In order to discard during a round, you must meet the following criteria:

* You must have at least one awesome point
* You must not have discarded during that round already
* You must not be the Card Czar for that round

You have a choice when discarding, you can either discard your entire hand and get an entirely new hand, or discard specific cards. To discard your entire hand you can simply:

* !discard

To discard specific cards, you can supply specific card indexes to the !discard command like so:

* !discard 0 1 2 5 6 7 9

And only those cards will be removed from your hand and replaced.

In both cases, you will lose 1 awesome point, and will be unable to discard again that round.

## Configuration

## Database setup