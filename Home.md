Branch is a simple esoteric programming language that operates on a binary tree as its data structure. Initially, the data is a one-node tree with 0 as the sole node's value. Nodes' values are `long long int`s. The instruction pointer moves forward by one each time unless modified by control flow. The data pointer is a node on the tree, initially the sole node.

Any byte that is not one of the recognized commands is ignored.

Binary operations will modify the current value, using its children as the left and right arguments. Any children that are not present will be filled in from STDIN (reading as an integer), with the left argument read first and the right argument read second.

The code is to be supplied as the first command line argument. Any other arguments must be integers and will be put onto the tree; the first value is the present node, and each other value is the left child of the previous value's node. So for example, `./branch code 1 2 3` will start with a tree looking like:

```
   [1]
   /
  2
 /
3
```