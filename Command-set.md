Overview
===

Important Notes
---
* The tape and the queue cannot hold the values 256 or -1. The string cannot be `"256"` or `"-1"`
* Character printing uses the NullScript [[code page]].
* When moving the cell pointer would put it below cell 0 or above cell 255 (on zero-based indexing), the cell pointer wraps around to the other side of the tape
* When getting a value from an empty queue, take input instead.

Tape Commands
---

|Command|Description|
|:---:|---|
|`]`|Increments the current cell|
|`[`|Decrements the current cell|
|`;`|Square the current cell|
|`.`|Print the current cell as a number|
|`,`|Print the current cell as a character|
|`~`|Set the current cell to 0|
|`&`|Get an integer from input|
|`^`|Get a character from input|
|`<`|Move the cell pointer left|
|`>`|Move the cell pointer right|
|`?`|Generates a random number, between 0 and the current cell|

Misc. Commands
---

|Command|Parameters|Description|
|:---:|:---:|---|
|`!`|-|Throw an error (implementation-dependant)|
|`{`|-|If the current cell is 0, skip past the next `}`|
|`}`|-|Go back to the previous `{`|

Queue commands
---

|Command|Parameters|Description|
|:---:|:---:|---|
|`*`|-|Push the current cell to the `PQ`|
|`'`|`a`|Set the current cell to `a`|
|`+`|`a, b`|Sets the current cell to `b + a`|
|`-`|`a, b`|Sets the current cell to `b - a`|
|`*`|`a, b`|Sets the current cell to `b * a`|
|`/`|`a, b`|Sets the current cell to `b ÷ a`|
|`"`|`a, b`|Sets the current cell to `b mod a`|
|`Ä`|`a`|If `a` is prime, set the current cell to 0. If composite, sets current cell to 2.|

String Commands
---

The memory can hold one string, `str`. Its maximum length is 2048 characters.

|Command|Parameters|Description|
|:---:|:---:|---|
|`$`|-|Input a string to `str`|
|`#`|-|Print `str`|
|`@`|`a`|Put `str`'s `a`th character into the current cell|
|`` ` ``|`a`|Put the current cell into the `a`th position of `str`|
|`…`|-|Push the length of `str`|

