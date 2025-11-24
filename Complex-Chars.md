# Complex chars are complex

## Issue 1: Symbol widths are inconsistent on terminal rendering 
* Some symbols (in particular Emojis) get rendered as wide chars and some as narrow chars.
* Some symbols in the spec are ambiguous on width
* Terminals are inconsistent with width, sometimes they advance the cursor 2 spaces when rendering, sometimes 1 

## Issue 2: Composite unicode codepoint glyphs are not supported by all terminals
Unicode supports complex composite glyphs which are made up of multiple unicode codepoints that are connected to create new symbols.

For example:
👨👩👧👦 => 1f468,1f469,1f467,1f466 => 👨‍👩‍👧‍👦

or 
🏳️🌈=> 1f3f3,fe0f,1f308  => 🏳️‍🌈 


When we are doing the SupportsEmoji test at start up we are writing out a complex glyph and measuring to sniff out whether the terminal supports complex composite symbols.

> NOTE: When we have composite unicode sequences and the terminal doesn't support it we select the first rune. That's because my belief is that when someone is authoring using one of these symbols they are expecting it to be a single symbol, not turn into multiple. So 👨👩👧👦  => 👨 and 🏳️🌈= > 🏳️ on systems that don't support Emoji.

# Scenarios
The primary issue driving this complexity is 
* **How do we represent a symbol which takes up 2 cells**? 
* **how do we make terminal output consistent?**

There are a bunch of scenarios which are hard to keep in your head, so I'm creating this document to track all of the scenarios.

## Notation notes
To describe these in a consistent way I'm adopting the following nomenclature.

There are classes of Symbols represented by letters:
* 😊/🏳️‍🌈 => Wide/Complex symbol
* n/N => Narrow/normal symbol
* s/S => Space symbol
* e/E => Empty symbol
* ? => Ambiguous symbol
* () => hidden symbol because it would be skipped by wide symbol before it.
If I need to talk about 2 chars of the same type I will use case to distinguish them.

To talk about each scenario I'm going to use the following chart. Read it as
Buffer + change = Buffer and Output.

## Scenario 0 - normal over normal.
This represents changing cell[1] from n to N.

|      |0|1|2|3|
|------|-|-|-|-|
|before|n|n|n|n|
|delta | |N| | |
|after |n|N|n|n| 

output=>nNnn


## Scenario 1 - Wide over normal
This is a wide char written over on top of normal characters

|      |0|1|2|3|
|------|-|-|-|-|
|before|n|n|n|n|
|delta | |😊| | |
|after |n|😊|(n)|n| 

output=>n😊n

Current: 
* We don't modify cell [2] but we invalidate the cache for cell[2].
* We advance by width of wide char which skips cell[2]

## Scenario 2 - Normal overwrites start of Wide
In this case a normal char overwrites the start of a wide char. 

|      |0|1|2|3|
|------|-|-|-|-|
|before|n|😊|(n)|n|
|delta | |N| | |
|after |n|N|n|n| 

output=>nNnn

Questions: 
* Is it ok to show the old cell[2] when cell[1] is changed?

Current: 
* we expand the dirtyRect by 1 to the right to make sure the cell[2] is updated.

## Scenario 3 - Normal overwrites end of Wide
In this case a normal char overwrites the end of a wide char. 

|      |0|1|2|3|
|------|-|-|-|-|
|before|n|😊|n|n|
|delta | | |N| |
|after |n|😊|(N)|n| 

output=>n😊n

Questions: 
* Do we keep cell[2] "hidden"? Or do we clobber the wide symbol in cell[2]?
* What about clipping? if we have dirty rect on the boundary of hidden cell it probably would draw over the 😊 symbol.

Current: 
* I think we would draw cell[2] which on some terminals would make the 😊 disappear.

Proposal:
* I think we should not draw cell[2] if the previous cell is wide char. This basically would make the write of N "not visible" until the wide char 😊  is removed. 
* We need to expand dirty rect to cover previous cell.

## Scenario 4 - Wide overlaps Start of Wide
In this case a Wide char overlaps the Start of a wide char. 

|      |0|1|2|3|
|------|-|-|-|-|
|before|n|😊|n|n|
|delta |🏳️‍🌈| | | |
|after |🏳️‍🌈|?|?|n| 

output=>UNDEFINED

Questions: 
* What do we do with cell[1]? 
* What do we do with cell[2]?

Proposal: output should be 🏳️‍🌈nn
|      |0|1|2|3|
|------|-|-|-|-|
|before|n|😊|(n)|n|
|delta |🏳️‍🌈| | | |
|after |🏳️‍🌈|(😊)|n|n| 
* This would mean that if the start of a widechar is overlapped, the end of the widechar becomes visible. 
* This also would mean that if the previous widechar is replaced with normal char the clobbered wide char would come back. It that OK?
* When rendering a wide char we need to make sure that the dirty rect is expanded by 2 to the right, even if it's not outside of clipping.

## Scenario 5 - Wide overwrites Start of Wide
In this case a Wide char overwrites the Start of a wide char. 

|      |0|1|2|3|
|------|-|-|-|-|
|before|n|😊|(n)|n|
|delta | |🏳️‍🌈| | |
|after |n|🏳️‍🌈|(n)|n| 

output=>n🏳️‍🌈n

I think this scenario works out of the box and doesn't require any new changes.

## Scenario 6 - Wide overlaps end of Wide
In this case a Wide char overlaps the end cell of a wide char. 

|      |0|1|2|3|
|------|-|-|-|-|
|before|n|😊|(n)|n|
|delta | | |🏳️‍🌈| |
|after |n|😊|🏳️‍🌈|n| 

output=>AMBIGIOUS

Question:
* What do we show for cell[1]? 

Current:
* We don't handle this scenario at all.

Proposal: Output should be: n😊n 
aka, start of w2 is skipped, so image is effective dropped until W1 is replaced with a narrow char. Not ideal, but?
|      |0|1|2|3|
|------|-|-|-|-|
|before|n|😊|(n)|n|
|delta | | |🏳️‍🌈| |
|after |n|😊|(🏳️‍🌈)|n| 
* If we follow the rules we have so far, then we would write the symbol into the cell, and expand the dirtyrect to the left by 1 because it could be an overlap. This would cause the previous wide char to be rendered, skipping the 2nd wide char. 
