Uppercase letters `A-M` will store the current data pointer to one of 13 pointer registers. Lowercase letters `a-m` will restore the data pointer from that register. `A` points to the root originally, and every time a new node is created, it will be stored in the next register, up to 12 times, unless a register has been manually set, in which case automatic assignment will stop. This does not include the nodes created by command line arguments. Nothing will happen if you try to jump to a register that isn't set.

`N-Z` will store the current _value_ to one of 3 registers, and `n-z` will set the value of the current data pointer to the data stored in that register. The initial values of `n-z` are the first up to 13 command line arguments, and the rest are uninitialized (that is, trying to set the value to them will do nothing).

The is a complete list of all commands / instructions.

|Command|Meaning|
|-------|-------|
|`!`|Logical NOT; set the current value to `1` if it is `0`, and `0` otherwise|
|`"`|The left and right children of the current node become children of a new node, which becomes the right child of the current node (with value 0)|
|`#`|Output the current value as a number|
|`$`|Read a number to the current value|
|`%`|Modulo; returns `0` if the right argument is `0`|
|`&`|Bitwise AND|
|`'`|The left and right children of the current node become children of a new node, which becomes the left child of the current node (with value 0)|
|`(`|Left Rotation (see the [rotations](https://github.com/hyper-neutrino/branch-lang/wiki/Rotations) page)|
|`)`|Right Rotation (see the [rotations](https://github.com/hyper-neutrino/branch-lang/wiki/Rotations) page)|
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
|`[`|Loop Start; if the current value is `0`, jump to the matching Loop End|
|`\`|Move to the right child (if absent, set it to `0`)|
|`]`|Loop End; if the current value is not `0`, jump to the matching Loop Start|
|`^`|Move to the parent (if absent, set it to `0`, and the current node becomes the parent's left child|
|`_`|Negate|
|`` ` ``|Pretty-print the tree. The upper half is the left side. Pointer values are included for debugging. The asterisk marks the current data pointer|
|`{`|Swap the values of the parent and the right child (creates the parent (this node as the left child) first if needed)|
|`\|`|Bitwise OR|
|`}`|Swap the values of the parent and the left child (creates the parent (this node as the right child) first if needed)|
|`~`|Bitwise NOT / complement|