Branch is a simple esoteric programming language that operates on a binary tree as its data structure. You can read more about it and how to use it on its [esolangs wiki page](https://esolangs.org/wiki/Branch).

## Full list of additional instructions

You can use extra instructions by putting `` ` `` and then another character. To add more built-ins, I may have three-byte extra functions by using two back-ticks. Also, if the character after `` ` `` is EOF, it behaves the same was as `` `P ``.

|Command|Description|
|-------|-----------|
|`` `D ``|Find the depth of the current subtree|
|`` `L ``|Slice the leaves off of the current subtree|
|`` `P ``|Pretty-print the tree. The `*` indicates the current node|