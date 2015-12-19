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

To start a new game you can use any of the following commands
```
!start
!join
!j
```
An optional number can be passed with these commands that will set the point limit for the game.

### Playing Cards

When a round begins if you are not the Card Czar, you will be sent your cards in a PM. Each card will be prefixed with the index in your hand. To play a card, you can either use the following command in the channel, or in PM:
```
!cah 2
```
Where 2 is the index of the card you want to play. If you are required to play 2 or more white cards you can do so by simply providing the extra indexes. For instance:
```
!cah 0 1 2
```
### Selecting A Winner

After all players have selected their cards for the round, it will be the Card Czar's duty to select the winner or the round. Each answer will be shown in the channel, and will have an index prefixed to the full text of each players answer. To select a winner, simply use the following command in the channel:
```
!cah 4
```
Where 4 is the index of the most amusing/funny/disturbing/politically incorrect answer.

### Discarding Cards

In order to discard during a round, you must meet the following criteria:

* You must have at least one awesome point
* You must not have discarded during that round already
* You must not be the Card Czar for that round

You have a choice when discarding, you can either discard your entire hand and get an entirely new hand, or discard specific cards. To discard your entire hand you can simply:
```
!discard
```
To discard specific cards, you can supply specific card indexes to the !discard command like so:
```
!discard 0 1 2 5 6 7 9
```
And only those cards will be removed from your hand and replaced.

In both cases, you will lose 1 awesome point, and will be unable to discard again that round.

## Configuration

There are three files that comprise the configuration of the Cards Against Humanity,
```
plugin_code/cards_against_humanity/config/config.js
plugin_code/cards_against_humanity/config/env/[production|development].json
plugin_code/cards_against_humantity/config/config.json
```
### plugin\_code/cards\_against\_humanity/config/config.js

This file shouldn't need to be edited, as it is responsible for loading the cards for the game from the card packs defined in this file and loading the production/development configurations. To disable a card pack, comment out the card packs you want to disable in the cardFiles dictionary and restart the bot.

### plugin\_code/cards\_against\_humanity/config/env/[production|development].json

#### Game Options

##### setTopic

This option should be set to true if you want the topic to be set or changed during games

##### topicBase

This string is used at the end of the topic that is to be set, so if the string supplied to this option is "|| Cards Against Humanity rules" and the topic to be set is "No game running!" then the topic will be set to "No game running! || Cards Against Humanity rules"

##### notifyUsers

Set this option to true if you want all users in the channel to be notified if a game is started in the channel. Not recommended for large channels as flood protection limits will greatly increase the time before startup.

##### pointLimit

This option sets the default points limit. The game will continue until one player reaches this point limit.

##### idleLimit

This option sets how many times a player can idle through a round before they are banned from rejoining. If this option is set to 2, then a player can idle twice, and rejoin, but if they idle a third time, they will not be allowed to rejoin the game.

##### secondsBeforeStart

This option sets the amount of seconds the game should wait before trying to start the first round.

##### roundMinutes

This option sets the amount of minutes a round should last. If all players select an answer the round will end instantly, but if a player idles, the round will last for this many minutes.

##### database

If this option is set to true, game details will be recorded in a database as specified in plugin\_code/cards\_against\_humanity/config/config.json

#### Plugin Options

##### channels

This option contains a list of channels that the plugin should respond to commands it defines.

##### channelsToExclude

This is an array of strings that the command should ignore commands in. Only used if the channels option is set to 'all'

##### channelsToJoin

This is an array of channels that the bot should join. The cards against humanity plugin doesn't support playing the games in multiple channels, so this should only contain one entry.

### plugin\_code/cards\_against\_humanity/config/config.json

This file contains the configuration for the database if you wish to record details of each game for stats.

## Database Setup

If you have the option to store game details in a database you should follow these steps.

### Initial setup

The database should be setup and details added to plugin\_code/cards\_against\_humanity/config.json

### Initialising the database

Run the following command to initialise the database:

For development:
```
NODE\_ENV=development node\_modules/.bin/sequelize db:migrate
```
For production:
```
NODE\_ENV=production node\_modules/.bin/sequelize db:migrate
```
### Fixing typos

Occasionally cards may have typos and will need to be fixed in both the json file and the database. When upgrading from a previous version the following command will fix these typos.

For development:
```
NODE\_ENV=development plugin\_code/cards\_against\_humanity/db/typo_fixes.js
```
For production:
```
NODE\_ENV=production plugin\_code/cards\_against\_humanity/db/typo_fixes.js
```
### Importing the cards to the database

After the database is initialized and running the typo fixes, run the following command to import the question and answer cards into the database.

For development:
```
NODE\_ENV=development plugin\_code/cards\_against\_humanity/db/db_setup.js
```
For production
```
NODE\_ENV=development plugin\_code/cards\_against\_humanity/db/db_setup.js
```
