Branch is a simple esoteric programming language that operates on a binary tree as its data structure. Initially, the data is a one-node tree with 0 as the sole node's value. Nodes' values are `long long int`s. The instruction pointer moves forward by one each time unless modified by control flow. The data pointer is a node on the tree, initially the sole node.

Any byte that is not one of the recognized commands is ignored.

Binary operations will modify the current value, using its children as the left and right arguments. Any children that are not present will be filled in from STDIN (reading as an integer), with the left argument read first and the right argument read second.

|Command|Meaning|
|-------|-------|
|`!`|Logical NOT; set the current value to `1` if it is `0`, and `0` otherwise|
|`"`||
|`#`|Output the current value as a number|
|`$`|Read a number to the current value|
|`%`|Modulo; returns `0` if the right argument is `0`|
|`&`|Bitwise AND|
|`'`||
|`(`||
|`)`||
|`*`|Multiplication|
|`+`|Addition|
|`,`|Read a character and set the current value to its codepoint|
|`-`|Subtraction|
|`.`|Output the current value as a character by codepoint (doesn't work well for values outside of the printable ASCII range)|
|`/`|Move to the left child (if absent, sets it to 0)|
|`0`|Set the current value to 0|
|`1`|Set the current value to 1|
|`2`|Set the current value to 2|
|`3`|Set the current value to 3|
|`4`|Set the current value to 4|
|`5`|Set the current value to 5|
|`6`|Set the current value to 6|
|`7`|Set the current value to 7|
|`8`|Set the current value to 8|
|`9`|Set the current value to 9|
|`:`|Division; returns `0` if the right argument is `0`|
|`;`|Copy the parent's value to the current value; if absent, creates a parent and sets its value to `0` and its left child to the current node|
|`<`|Less Than; `1` if the left argument is strictly less than the right argument and `0` otherwise|
|`=`|Equal To; `1` if the left argument is equal to the right argument and `0` otherwise|
|`>`|Greater Than; `1` if the left argument is structly greater than the right argument and `0` otherwise|
|`?`|Conditional Branch; go to the left child if the current argument is `0` and the right child otherwise; if the child is absent, create it and set it to `0`|
|`@`|Swap the values of the left and right children (creates them and sets them to `0` if absent) without modifying the structure of the tree|
|`A`||
|`B`||
|`C`||
|`D`||
|`E`||
|`F`||
|`G`||
|`H`||
|`I`||
|`J`||
|`K`||
|`L`||
|`M`||
|`N`||
|`O`||
|`P`||
|`Q`||
|`R`||
|`S`||
|`T`||
|`U`||
|`V`||
|`W`||
|`X`||
|`Y`||
|`Z`||
|`[`|Loop Start; if the current value is `0`, jump to the matching Loop End|
|`\`|Move to the right child (if absent, set it to `0`)|
|`]`|Loop End; if the current value is not `0`, jump to the matching Loop Start|
|`^`|Move to the parent (if absent, set it to `0`, and the current node becomes the parent's left child|
|`_`||
|`` ` ``|placeholder|
|`a`||
|`b`||
|`c`||
|`d`||
|`e`||
|`f`||
|`g`||
|`h`||
|`i`||
|`j`||
|`k`||
|`l`||
|`m`||
|`n`||
|`o`||
|`p`||
|`q`||
|`r`||
|`s`||
|`t`||
|`u`||
|`v`||
|`w`||
|`x`||
|`y`||
|`z`||
|`{`||
|`|`|Bitwise OR|
|`}`||
|`~`|Bitwise NOT / complement|