Tape Commands
---

|Command|Description|
|:---:|---|
|`]`|Increments the current cell|
|`[`|Decrements the current cell|
|`;`|Square the current cell|
|`.`|Print the current cell as a number|
|`,`|Print the current cell as a [[character\|code page]]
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

List Commands
---

|Command|Parameters|Description|
|:---:|:---:|---|
|`ø`|-|Push an empty list|
|`Ω`|`a, b`|Push a list of length `b` containing `a`|
