You can modify the structure of the tree via _rotations_. These work just like the simple rotations that [AVL trees](https://en.wikipedia.org/wiki/AVL_tree) use for self-balancing.

Here's a visualization of a left-rotation:

```
  X            [Y]
 / \           / \
a  [Y]   ->   X   c
   / \       / \ 
  b   c     a   b
```

And here's a text description: the current node moves up to its parent's location, its left child becomes its former parent's right child, and its former parent is now its left child.

A right-rotation is just the same but reflected:

```
    X       [Y]
   / \      / \
 [Y]  c -> a   X
 / \          / \
a   b        b   c
```

And its text description: the current node moves up to its parent's location, its right child becomes its former parent's left child, and its former parent is now its right child.

AVL trees also use double-rotations, which are just a combination of a left rotation and a right rotation or vice versa.

Note that rotating Y left and then X right will result in the same tree as before.

If the parent does not exist, it will be created with value 0.

Note that these rotations only really make sense if you are left rotating from a node that is its parent's right child, or vice versa. If you right rotate a right child or left rotate a left child, it will do the following:

```
   c       [a]       b
  / \  <-  / \  ->  / \
[a]  b    b   c    c  [a]
```

The new parent node will be created first if both children are absent.