# UNO

This plugin plays the popular card game UNO over IRC

Please note that this plugin is in beta

## Commands

### Public Commands
* **!cards** - Show the cards you have in your hand.
* **!challenge** - Challenge a player if they haven't said uno before playing their second to last card, or other events (Not currently implemented)
* **!join** - Join, or start, a new game. 
* **!j** - Alias for join command.
* **!quit** - Quit from the game. 
* **!score** - Show each players current score. (Not currently implemented)
* **!start** - Start the game if there are 
* **!stop** - Stop the currently running game.
* **!uno** - Declare you have one card left before playing your second last card (Not currently implemented)

### Private Commands
* **!udraw** - Draw a card from the deck
* **!uend** - End your turn prematurely
* **!uplay # [color]** - Play a card from your hand, where # represents the numbered index of the card you wish to play. Supply one of [red,blue,green,yellow] to specify a colour when playing a Wild/Wild Draw Four card.

All of these commands are case insensitive and are trimmed for whitespace so "!start" and "    !StaRt" will work the same.

## Playing