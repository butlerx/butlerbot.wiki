This plugin manages a bookclub keeping track of what books have been read and to read and choosing which book will be read.

# Commands
## Channel Commands
- **!current** - prints this months book
- **!next** - prints next months book
- **!suggest [title];[author];[pages]** - adds a book to the list of suggestions
- **!listbooks** - pms a list of suggestions
- **!listread** - pms a list of read books

## PM Commands
- **!listbooks** - pms a list of suggestions
- **!listread** - pms a list of read books

# Usage
## current
To get this months book:

```
<@butlerx> !current
<butlerbot> This months book is The Sphere by Michael Crichton by creadak
```

## next
To get next months book:

```
<@butlerx> !next
<butlerbot> Next months book is The Trial by Franz Kafka suggested by fgsfds_lo
```

## Suggest
To suggest a book to be read:

```
<butlerx> !suggest Do Androids Dream of Electric Sheep?; Philip K. Dick; 210
<butlerbot> Book added!
```

It parses to the ; to seperate in put input. It doesn't require all the arguments to add a book

```
<butlerx> !suggest Do Androids Dream of Electric Sheep?; Philip K. Dick
<butlerbot> Book added!
```

will add it without a page number

```
<butlerx> !suggest Do Androids Dream of Electric Sheep?
<butlerbot> Book added!
```

will add it as author unknown

## List
To get a list of books that have already been suggested either in channel or pm

```
<butlerx> !listbooks
<butlerbot>  [0] Brave New World by Aldous Huxley suggested by fgsfds_lo, http://www.amazon.co.uk/Brave-New-World-Aldous-Huxley/dp/0099518473
<butlerbot>  [1] Catch-22 by Joseph Heller suggested by gamma, http://www.amazon.co.uk/Catch-22-Joseph-Heller/dp/0099477319
<butlerbot>  [2] Cryptonomicon by Neal Stephenson suggested by cooker3, http://www.amazon.co.uk/Cryptonomicon-Neal-Stephenson/dp/0099410672
<butlerbot>  [3] Fahrenheit 451 by Ray Bradbury suggested by fgsfds_lo, http://www.amazon.co.uk/Fahrenheit-451-Flamingo-Modern-Classics/dp/0006546064
```

To get a list of books that have already been read either in channel or pm

```

<butlerx> !listread
<butlerbot> August: The Martian by Andy Weir suggested by butlerx, http://www.amazon.co.uk/Martian-Andy-Weir/dp/1785031139
<butlerbot> September: Ready Player One by Ernest Cline suggested by gamma, http://www.amazon.co.uk/Ready-Player-One-Ernest-Cline/dp/0099560437
<butlerbot> October: The Hitchhikers Guide to the Galaxy by Douglas Adams suggested by , http://www.amazon.co.uk/Hitchhikers-Guide-Galaxy-Douglas-Adams/dp/0330508539
<butlerbot> November: World War Z by Max Brooks suggested by , http://www.amazon.co.uk/World-War-Export-Brooks-Max/dp/0715645110
<butlerbot> December: The Sphere by Michael Crichton suggested by , http://www.amazon.co.uk/Sphere-Michael-Crichton-ebook/dp/B007UH4G9C
```

# Configuration
## channels
This option contains a list of channels that the plugin should respond to commands it defines.

## channelsToExclude
This is an array of strings that the command should ignore commands in. Only used if the channels option is set to 'all'

## channelsToJoin
This is an array of channels that the bot should join. 

## topicBase
This is the base for the topic for the channel to be based off.

## setTopic
Tells the bot if it should set the topic for the channel or not.
