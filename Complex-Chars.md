# Complex chars are complex

## Issue 1: Symbol widths are inconsistent on terminal rendering 
* Some symbols (in particular Emojis) get rendered as wide chars
* Some symbols are ambiguous on width.
* Terminals are inconsistent with the layout, sometimes they advance the cursor 2 spaces when rendering, sometimes 1

## Issue 2: Composite unicode codepoint glyphs are not supported by all terminals
Unicode supports complex unicode glyphs which are made up of multiple unicode symbols that are connected to create new symbols.

For example:
👨👩👧👦 => 1f468,1f469,1f467,1f466 => 👨‍👩‍👧‍👦

or 
🏳️🌈=> 1f3f3,fe0f,1f308  => 🏳️‍🌈 

The primary issue behind both of these is **How do we represent a symbol which takes up 2 cells**?
For simplicity sake, I'm going to call it WideChars versus NarrowChars.

When we are doing the SupportsEmoji test at start up we are writing out a complex glyph and measuring to sniff out whether the terminal supports complex composite symbols.

# Scenarios
There are a bunch of scenarios which are hard to keep in your head, so I'm creating this document to track all of the scenarios.

## Notation notes
To describe these in a consistent way I'm adopting the following nomenclature.

There are classes of Symbols represented by letters:
* 😊 => Wide/Complex symbol
* n => Narrow/normal symbol
* s => Space symbol
* e => Empty symbol
* ? => Ambiguous symbol
If I need to talk about 2 chars of the same type I will use case to distinguish them.

To talk about each scenario I'm going to use the following chart. Read it as
Buffer + change = Buffer and Output.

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
|after |n|😊|e|n| 

output=>n😊n

Questions: 
* What do we put into the overlapped cell?
Current: 
* We don't modify cell [2] but we invalidate the cache for cell[2].

## Scenario2 - Normal overwrites start of Wide
In this case a normal char overwrites the start of a wide char. 

|      |0|1|2|3|
|------|-|-|-|-|
|before|n|😊|n|n|
|delta | |N| | |
|after |n|N|n|n| 

output=>nNnn

Questions: 
* Is it ok to show the old cell[2] when cell[1] is changed?
Current: 
* If we want cell[2] to be updated we need to expand the dirtyRect by 1 to the right to make sure the cell[2] is updated.

