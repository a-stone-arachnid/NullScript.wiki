Memory
---
NullScript has the following constructs:
* A 256-cell tape of integers
* An 8-item queue
* A 2048-character string

Each spot in the queue can hold data of any type. If the queue overflows, the first item is forgotten and everything else files down. If it underflows, a value is taken from input.

Any non-integer value is pushed automatically.

Example:

    "foo" 'r YES ø ø T

makes the queue equal

    ["list", [], YES, 'r', "foo"]

Types
---

|Name|Short Name|Description|
|:---:|:---:|---|
|Integer|`int`|4-byte signed number, cannot equal -1 or 256|
|Boolean|`bool`|Is equal to either `YES` or `NO`|
|String|`str`|A list of characters|
|Character|`char`|An integer in the range [0, 255]|
|Array|`list`|A sequence of 0 or more of the above types|
