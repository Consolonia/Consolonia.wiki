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

These changes represent classes of Symbols:
* w => Wide symbol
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
|+| |N| | |
|after |n|N|n|n| 

output=>nNnn



