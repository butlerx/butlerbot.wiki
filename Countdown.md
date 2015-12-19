# Countdown

This plugin plays an IRC version of the popular British game show Countdown

## Commands

### Public Commands
* **!accept [nick]#** Accept a challenge from a player.
* **!buzz [word]** - Guess a word during the conundrum round.
* **!cd [string]** - Lets you select consonants and vowels during a letters round, and large and small numbers in a numbers round
* **!challenge [nick] [config aguments]** - Challenge someone to a game.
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
```
!challenge nick
```
Where nick is the nickname of the player you wish to challenge to a game. The challenged player will be told they have been challenged and can accept the challenge at their leisure.

If you challenge a player who has already challenged you, this command will function as an accept.

You can control the length of a round by specifying the round length in the challenge.
```
!challenege nick letters:30 numbers:60 conundrum:30
```
You can specify any or none of the rounds and lengths are passed in seconds

### Accepting a Challenge

To accept a challenge simply use the following command:
```
!accept nick
```
Where nick is the nickname of the player whose challenge you wish to accept. The challenger will be asked to join the game and only after the challenger joins will the challenge be removed. This means that if you accept, but the challenger isn't around or can't play, the challenge remains valid.

If you accpet a challenge from a player who hasn't challenged you, this command will challenge that player.

### Listing Challenges

If you have been away from the channel a while and wish to see who has challenged you since you were last active use the following command:
```
!list
```
This will show both challenges you have issues, and challenges that have been issued against you.

### Selecting letters

When it is your turn to select letters for the round, you will be able to do so with a command similar to:
```
!cd ccvccvccv
```
Where c is a consonant, and v is a vowel. Each selection must have at least three vowels, so cccccvvvv would be a valid argument to this command while cccccccvv would not.

### Playing letters

After the rounds letters are selected, you will be PM'd with the letters for the round. For instance the letters for the round are:

`G Y H D N O U E R`

You can play a word (hound, for instance) with the following command:
```
!cd hound
```
If you spot a longer word, (such as in this instance, greyhound), you can resubmit an answer.

Letters may not be reused more than once, and words must be at least three letters long to be valid submissions.

### Selecting numbers

When it is your turn to select numbers for the round, you will be able to do so with a command similar to:
```
!cd llssss
```
Where l is a large number and s is a small number. Each selection can have a maximum of 4 large numbers, so llllss is a valid argument for this command, however llllll is not.

### Playing numbers

After the round numbers are selected you will be PM'd the numbers and the target for the round. For instance, the numbers for the round are 75 50 2 3 8 7 and the target for the round is 812.

Maths expressions can use the following characters:

`1 2 3 4 5 6 7 8 9 0 + - * / ( )`

Spaces are also allowable. All other characters are invalid, meaning that 1 + 2 - 3 would be a valid expression, while 3^3 would not.

Answers must also result in a whole number, and may not reuse numbers more times than they appear.

In this case the target can be achieved with the following expression: 7 * 2 * (50 + 8) so to play this, use the following command in PM:
```
!cd 7 * 2 * (50 + 8)
```
### Locking your answer

In order to lock your answer you can use the following command either in the Countdown channel or in PM:
```
!lock
```
This will lock your answer, and you will not be able to change it. If both players lock in their answer the round will end and the game will move on to the next round after scores are updated.

### Conundrum

During the conundrum round, a 9 letter word will be jumbled and displayed.

You can then guess the conundrum with the !buzz command.

For instance, if the conundrum is `C H I N A L U N G`, you can correctly guess the conundrum with the following in the countdown channel:
```
!buzz launching
```
## Configuration

### letterOptions

#### vowels

This is a dictionary of the vowels that should be included in the game and the amount of them that should be included in the pool.

#### consonants

This is a dictionary of the consonants that should be included in the game and the amount of them that should be included in the pool.

### numberOptions

#### large

This is an array of the numbers that should be used for the large numbers pool.

#### small

This is an array of the numbers that should be used doe the small numbers pool.

### roundOptions

#### letters

This is an array of numbers indicating which rounds should be run as letter games.

#### numbers

This is an array of numbers indicating which rounds should be run as number games.

#### lettersRoundMinutes

This option specifies how many minutes letter games should last.

#### numbersRoundMinutes

This option specifies how many minutes number games should last.

#### conundrumRoundMinutes

This option specifies how many minutes conundrums should last.

#### secondsBeforeConundrum

This option specifies how many seconds the game should wait before starting the conundrum round.

#### minimumVowels

This option specifies the minimum amount of vowels each letter round should have.

#### minimumConsonants

This option specifies the minimum amount of consonants each letter round should have.

### gameOptions

#### setTopic

This option should be set to true if you want the topic to be set or changed during games.

#### topicBase

This string is appended to the end of the topic every time the topic is changed. If this option is set to "|| Countdown rules" and the topic is set to "No game running!" then the topic will be set to "No game running || Countdown rules".

#### minutesBeforeStart

This option specifies how many minutes to wait for the other player to join.

#### maxIdleCount

This option specifies how many times a player can idle through a round, before the game declares the other player the winner.

### pluginOptions

#### channels

This option contains a list of channels that the plugin should respond to commands it defines.

#### channelsToExclude

This is an array of strings that the command should ignore commands in. Only used if the channels option is set to 'all'.

#### channelsToJoin

This is an array of channels that the bot should join. The countdown plugin doesn't support playing the games in multiple channels, so this should only contain one entry.
