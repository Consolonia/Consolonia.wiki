# Complex chars are complex

## Issue 1: Symbol are inconsistent on terminal rendering 
Some symbols (in particular Emojis) get rendered as wide chars
Some symbols are ambigious on width

## Issue 2: Complex unicode glyphs are sometimes honored sometimes not



|cells |0|1|2|3|
|------|-|-|-|-|
|buffer|s|s|s|s|
|change| |w| | |
|buffer|s|w|?|s| 
|render|s|w| |s|
