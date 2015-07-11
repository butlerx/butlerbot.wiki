# Countdown

This plugin plays an IRC version of the popular British game show Countdown

## Commands

### Public Commands
* **!accept [nick]#** Accept a challenge from a player.
* **!buzz [word]** - Guess a word during the conundrum round.
* **!cd [string]** - Lets you select consonants and vowels during a letters round, and large and small numbers in a numbers round
* **!challenge [nick]** - Challenge someone to a game.
* **!join** - Join to the currently running game.
* **!j** - Alias for join command.
* **!list** - Shows challenges sent to you and challenges you have sent.
* **!lock** - Locks your answer in, and if both players !lock the current round will end.
* **!quit** - Alias for !stop.
* **!stop** - Stops the currently running game

### Private Commands
* **!cd [word|maths expression]** - Play a word or maths expression for the current round.
* **!lock** - Locks your answer in, and if both players !lock the current round will end.

All of these commands are case insensitive and are trimmed for whitespace so "!j" and "    !J" will work the same

## Playing

### Challenging a Player

To issue a challenge use the following command:

!challenge nick

Where nick is the nickname of the player you wish to challenge to a game. The challenged player will be told they have been challenged and can accept the challenge at their leisure.

If you challenge a player who has already challenged you, this command will function as an accept.

### Accepting a Challenge

To accept a challenge simply use the following command:

!accept nick

Where nick is the nickname of the player whose challenge you wish to accept. The challenger will be asked to join the game and only after the challenger joins will the challenge be removed. This means that if you accept, but the challenger isn't around or can't play, the challenge remains valid.

If you accpet a challenge from a player who hasn't challenged you, this command will challenge that player.

### Selecting letters and numbers

### Playing letters

### Playing numbers

### Locking your answer

In order to lock your answer you can use the following command either in the Countdown channel or in PM:

* !lock

This will lock your answer, and you will not be able to change it. If both players lock in their answer the round will end and the game will move on to the next round after scores are updated.

### Conundrum

## Configuration