---
title: "Chapter 8: Binary Search Trees"
---
### Introduction

So far, we have looked at sorting using *arrays*, which are ordered and have a fixed size. While they support fast lookups and insertions (i.e., finding and assigning `A[i]` take $O(1)$ time), they have no other perks: insertions and deletions do not maintain any sorted-ness of the elements; it is difficult to add more elements or remove elements without dynamic resizing, and searching for an element is slow, taking $O(n)$ time.

In most contexts, we would want a data structure that supports these additional features and supports them *better*. In the next few chapters, we turn our attention to **binary search trees** and its variants, and see how they perform with respect to these requirements.

---
### What Is A Binary Search Tree (BST)?

First, let's establish some key definitions:

>[!abstract] Graphs
>A **graph** is a data structure consisting of **nodes** (also known as **vertices**, in a more abstract sense) and **edges**. In general, nodes are referred by their **key**, and can contain other data known as **values**; meanwhile, edges connect nodes (either between two nodes, or from a node to itself). Edges can be **undirected** (i.e., no distinction between going from node $A$ to node $B$ and going from node $B$ to node $A$), or **directed**.

>[!abstract] Binary trees
>A **tree** is a type of directed graph that satisfies the following conditions:
>- It must be **acyclic**
>- It must be **connected**
>
>The node which has no **parent** (i.e., not "pointed to" by any other node in the tree) is known as the **root** of the tree. A node which has no children is known as a **leaf**.
>
>A **binary tree** is a tree where each node has at most two **children** (i.e., each node "points to" at most two other nodes). We call these the **left** and **right subtrees** respectively.
>
>In pseudocode, we can represent a binary tree as an **abstract data structure (ADT)** with the following attributes:
>```
>BST:
>    key = NIL      // Holds the node's key
>    val = {}       // Holds other relevant values
>    parent = NIL   // Points to the parent; the root has parent = NIL
>    left = NIL     // Points to the left subtree, e.g., x.left
>    right = NIL    // Points to the right subtree, e.g., x.right
>```

Now, we can define BSTs:

>[!abstract] Binary search trees
>A **binary search tree (BST)** is binary tree that also satisfies the **binary-search-tree property**, which says that for a particular node in the BST with key `x`:
>- If a node is in the left subtree `x.left`, then its key must be $\leq$ `x`
>- If a node is in the right subtree `x.right`, then its key must be $\geq$ `x`

For example, here's an example of a BST:

![[bst-1.png|419]]

However, this one is not a BST, since the key `12` is smaller than the key of the root (`15`), even though it is in the root's right subtree:

![[bst-2.png|414]]

There is one other important definition to cover:

>[!abstract] Height of a BST
>The **height** of a BST $T$, denoted $h(T)$, is length of the longest path from the root to a leaf. Formally, it is defined as follows:
>- If the BST is `NIL`, $h(T) = -1$.
>- Otherwise, $h(T) = \max\{h(T.left), \ h(T.right)\} + 1$.

In the first BST above, the node with key `11` has a height of $0$, while the root has a height of $2$. The height of a tree will become relevant when we study height-balanced trees in a later section.

---
### Operations on BSTs

Now that we have defined BSTs, we can take a look at the operations that BSTs support.

#### `SearchMin`

This simple procedure simply returns the node with the smallest key:

```
1  SearchMin(T):
2      if T == NIL:
3          return NIL
4      else if T.left == NIL:
5          return T
6      else:
7          return SearchMin(T.left)
```

If `T` is empty, then there is nothing to be returned. If `T` has no left subtree, then there are no elements whose key is smaller than its own, so we return `T` itself. Otherwise, the smallest key must belong to a node in its left subtree, so we recursively call `SearchMin` on the left subtree.

Let the height of `T` be $h$. Then, since each recursive call is on a child node with a height that is $1$ smaller, we get the almost-trivial recurrence:

$$T(h) = T(h - 1) + O(1) = O(h)$$

`SearchMax` is implemented similarly, and also has a running time of $O(h)$.

---
#### `Search`

For a start, we have the `Search` procedure on a target `key`, which returns the node with that key if it exists, and `NIL` otherwise:

```
1  Search(T, key):
2      if (T == NIL) or (key == T.key):
3          return T
4      else if key < T.key:
5          return Search(T.left, key)
6      else:
7          return Search(T.right, key)
```

Calling `Search(T, 11)` on the BST above with target `key = 11`:

![[bst-1.png|419]]

| `T.key` | `T.key` vs. `key` | Search in? |
| ------- | ----------------- | ---------- |
| `15`    | `key` $<$ `T.key` | `T.left`   |
| `7`     | `key` $>$ `T.key` | `T.right`  |
| `11`    | `key` $=$ `T.key` | (end)      |

If we called `Search(T, 12)` instead:

| `T.key`             | `T.key` vs. `key` | Search in? |
| ------------------- | ----------------- | ---------- |
| `15`                | `key` $<$ `T.key` | `T.left`   |
| `7`                 | `key` $>$ `T.key` | `T.right`  |
| `11`                | `key` $>$ `T.key` | `T.right`  |
| (`T` is `NIL`; end) |                   |            |
This means that `key` does not exist in the BST.

A similar mechanism to `SearchMin` means that the running time of `Search` is $O(h)$ as well.

---
#### `Insert`

The `Insert` procedure inserts a new `key` with value `val` into the BST if `key` does not already exist:

```
1  Insert(T, key, val):
2      if T == NIL:
3          T = BST(key, val, NIL, NIL)
4      else if key == T.key:
5          return
6      else if key < T.key:
7          if T.left == NIL:
8              T.left = BST(key=key, val=val, parent=T)
9          else:
10             Insert(T.left, key, val)
11     else:
12         if T.right == NIL:
13             T.right = BST(key=key, val=val, parent=T)
14         else:
15             Insert(T.right, key, val)
```

The first two branches handle the special cases when `T` is empty (in which case we simply set `T` to be the new node itself) and when the `key` already exists in `T` (in which case we do nothing). Otherwise, if `key` $<$ `T.key` (and similarly for the case where `key` $>$ `T.key`), then the new node must belong in `T.left` to preserve the BST property. There are two cases:

- If `T.left` is empty, we set `T`'s left subtree to point to the new node directly.
- If `T.left` is non-empty, we recursively insert the new node into the left subtree.

Calling `Insert(T, 16, _)` on the BST above with target `key = 16` (with some irrelevant `val`):

![[bst-1.png|419]]

| `T.key` | `T.key` vs. `key` | Insert into?                                              |
| ------- | ----------------- | --------------------------------------------------------- |
| `15`    | `key` $>$ `T.key` | `T.right`                                                 |
| `20`    | `key` $<$ `T.key` | `T.left`                                                  |
| `17`    | `key` $<$ `T.key` | `T.left` is `NIL`, so set `T.left = BST(16, _, NIL, NIL)` |
The new BST looks like:

![[bst-insert.png|413]]

As with `Search`, each recursive call inserts into a node with a height that is $1$ smaller, so the running time of `Insert` is also $O(h)$.

---
#### `Delete`

>[!info] Section outline
>This section is a little more complicated; this is the general flow:
>1. We try to derive the intuition for how to implement `Delete` properly.
>2. Some helper functions like `IsLeftChild` and `Connect` are implemented to help with writing `Delete`.
>3. We walk through each of the three cases to see how `Delete` works.
>4. Finally, we examine the `SearchMin` procedure to help us analyse the running time of `Delete`.

However, deleting a node from a tree is much less straightforward—if we simply "remove" the node, what goes in its place? Furthermore, this replacement has to ensure that the BST property is maintained. For example, if we attempted to delete the node with key `15` in the BST above, we should replace it? If we simply took the left subtree's root, we can ensure that all the elements in the right subtree still have keys that are larger than the new root's, but then the maintenance of the BST property is not guaranteed in the now-disrupted left subtree.

![[bst-delete.png]]

Let's think a little more about the correct way to do this:

1. **Case 1: The node to be deleted has no children.** This is the easiest case—we simply "remove" it by setting its parent's child to `NIL`.

2. **Case 2: The node to be deleted has one child, `c`.** This is also an easy case—we set `c`'s parent to its own parent `p`, and set `p`'s child (be it left or right subtree) to point to `c`.

3. **Case 3: The node to be deleted has two children**. To preserve the BST property, we need to replace the node to be deleted with something whose key is larger than its own, but also smaller than the remaining values in the right subtree. In other words, we need to find its **successor** (i.e., the node whose key is immediately larger than the node's key in the BST).

Let's consider how to find the successor of a node which has two children (we shall consider the problem of finding the successor of any node in a later section). In particular, we know that its right subtree is non-empty, so its successor must be the node with the smallest key in the right subtree, which we can find with `s = SearchMin(d.right)`, where `d` is the node to be deleted. That's one problem solved!

For convenience, we define the following helper functions:
- `IsLeftChild(T)`, which returns `true` if `T` is the left child of its parent, `false` if it's the right child, and `NIL` if `T` is `NIL` or has no parent
- `Connect(parent, child, isLeft)`, which connects the `parent` node and the `child` node as the left subtree if `isLeft` is `true`, and as the right subtree if `isLeft` is `false` (both directions)

```
1  IsLeftChild(T):
2      if T == NIL:
3          return NIL
4      else if T == T.parent.left:
5          return true
6      else:
7          return false

1  Connect(parent, child, isLeft):
2      child.parent = parent
3      if isLeft == true:
4          parent.left = child
5      else if isLeft == false:
6          parent.right = child
```

Let's take a closer look at the implementation of `Connect` so that things are clearer. Consider the following scenario, where bold circles represent parents and hollow circles represent children:

![[connect-1.png|468]]

After line 2 (`c` now sees that `p` is its parent, but `p` doesn't know that `c` is its right child yet):

![[connect-2.png|465]]

After lines 3 and 4 (assuming `isLeft` is `false`):

![[connect-3.png|467]]

Now, `p` also recognises that `c` is its right child.

Finally, we can complete the `Delete` procedure:

```
1  Delete(T):
2      if T.left == NIL and T.right == NIL:             // Case 1: No children
3          isLeft = IsLeftChild(T)
4          if isLeft == true:
5              T.parent.left = NIL
6          else if isLeft == false:
7              T.parent.right = NIL
8
9      else if T.left == NIL or T.right == NIL:         // Case 2: One child
10         tParent = T.parent
11         child = (T.right == NIL) ? T.left : T.right
12         Connect(tParent, child, IsLeftChild(T))
13
14     else:                                            // Case 3: Two children
15         succ = SearchMin(T.right)
16         Delete(succ)
17         Connect(T.parent, succ, IsLeftChild(T))
18         Connect(succ, T.left, true)
19         Connect(succ, T.right, false)
```

We shall use this example once again (except in case 3b where node `17` has a right child):

![[bst-1.png|419]]


**Case 1: Delete node with key `17`**

```
2      if T.left == NIL and T.right == NIL:
3          isLeft = IsLeftChild(T)
4          if isLeft == true:
5              T.parent.left = NIL
6          else if isLeft == false:
7              T.parent.right = NIL
```

Let `T` be the node with key `17`.
- On line 3, `isLeft` is `true`, since it is the left child of its parent (the node with key `20`, call `p`).
- Then, line 5 sets the left child of `p` to `NIL` (i.e., it no longer has a left child).
- Now, there is no longer a pointer from the main tree to `T`, and `T` has been deleted.

![[delete-case-1.png]]

---

**Case 2: Delete node with key `20`**

```
9      else if T.left == NIL or T.right == NIL:
10         tParent = T.parent
11         child = (T.right == NIL) ? T.left : T.right
12         Connect(tParent, child, IsLeftChild(T))
```

Let `T` be the node with key `20`.
- On line 10, `tParent` is the node with key `15`.
- On line 11, `child` is the node with key `17`, which is its left child (since `T.right` is `NIL`).
- On line 12, `IsLeftChild(T)` returns `false` since `T` is the right child of `tParent`.
- The call `Connect(tParent, child, false)` attaches `child` as the right child of `tParent`.
- Now, `tParent.right` points to `child` and `child.parent` points to `tParent`, so there is no longer a pointer from the main tree to `T`, and `T` has been deleted.

![[delete-case-2.png]]

---

**Case 3a (Successor has no children): Delete node with key `7`**

```
14     else:
15         succ = SearchMin(T.right)
16         Delete(succ)
17         Connect(T.parent, succ, IsLeftChild(T))
18         Connect(succ, T.left, true)
19         Connect(succ, T.right, false)
```

Let `T` be the node with key `7`.
- On line 15, `succ` is the node with key `11`.
- On line 16, we delete `succ`.
- On line 17, we set `succ` as `T`'s parent's right child, since `T` was the right child of `T.parent`.
- On lines 18 and 19, we set `T`'s left child (the node with key `6`) as `succ`'s left child, and set `T`'s right child (which is `NIL`, since we already deleted its right child `succ`) as `succ`'s right child.
- Now, `T`'s original parent no longer points to `T`, and `T` has been deleted.

![[delete-case-3a.png]]

**Case 3b (Successor has one child): Delete node with key `15`**

```
14     else:
15         succ = SearchMin(T.right)
16         Delete(succ)
17         Connect(T.parent, succ, IsLeftChild(T))
18         Connect(succ, T.left, true)
19         Connect(succ, T.right, false)
```

Let `T` be the node with key `15`.
- On line 15, `succ` is the node with key `17`.
- On line 16, we delete `succ`, which sets `20`'s left child to `18` thanks to case 1.
- On line 17, `T`'s parent was `NIL` since it was the root of the tree, so `Connect` with `IsLeftChild(T)` returning `NIL` makes this line do nothing.
- On lines 18 and 19, we set `T`'s left child (the node with key `7`) as `succ`'s left child, and set `T`'s right child (the node with key `20`) as `succ`'s right child.
- Now, `T` has nothing that points to it, and `T` has been deleted.


![[delete-case-3b.png]]

Looking at `SearchMin` again, something that you might have noticed is that in case 3, the successor found on line 15 never has two children:

```
1  SearchMin(T):
2      if T == NIL:
3          return NIL
4      else if T.left == NIL:
5          return T
6      else:
7          return SearchMin(T.left)
```

- Remember that in case 3, we look for the successor in `T.right`. Hence, any value found in this subtree has to have a key that is $\geq$ `T.key`.
- From `SearchMin`, if the successor `s` had two children, then in particular, it has a left child.
- Then, by line 7, we would be recursing in the `s.left`, which contradicts the fact that `SearchMin` returns `s` upon termination.
- Hence, `s` cannot have two children. More strictly, either it has no children (as in case 3a), or it has only one child which is a right child (as in case 3a; if its only child were a left child, the same proof by contradiction illustrates that this is not possible). 

So what's the running time of `Delete`? Clearly, `IsLeftChild` and `Connect` both take $O(1)$ time to set the pointers, and `SearchMin` takes $O(h)$ time. Hence, each of the first two cases takes $O(1)$ time, while the third case involves a `SearchMin` in $O(h)$ time followed by a constant number of operations (since we have seen that there are no further calls to `Delete` on `succ`). Thus, `Delete` has a running time of $O(h) + O(1) = O(h)$ as well. 

---
#### `TreeSuccessor` and `Successor`

##### `TreeSuccesor` (Finding the successor of a node *in* the BST)

Let's turn our attention back to the problem of finding the successor of a node `T` (here, we shall assume that all keys are distinct). There are two cases here:

1. **Case 1: `T` has a right child**. Then, as we've seen in `Delete`, the successor is simply the smallest value in the right subtree, which we can find with `SearchMin(T)`.

2. **Case 2: `T` has no right child.**
	- Then, where could its successor be? It can't be in the left subtree thanks to the BST property, so we have to search upwards—but how far up?
	- Observe that as long as we're in the *right* subtree of a node, then the parent must be $<$ `T.key` thanks to the BST property once again, so the successor cannot be found yet.
	- Therefore, we search upwards until we're in a *left* subtree, then return the parent.
	- We know that the parent is larger than `T.key`, but more precisely, we also know that it is the *smallest* key larger than `T.key`:
		- Suppose not. Let the node returned be `p`. Then, the true successor `succ` has a key smaller than `p.key`.
		- Hence, `succ` must be in `p`'s left subtree thanks to the BST property.
		- However, we are still in the right subtree of `p` while iterating upwards, which means `T.key` $>$ `p.key`.
		- This means that `T.key` $>$ `p.key` $>$ `succ.key`, which contradicts the assumption that `succ` is `T`'s successor. 
		- Hence, `p` is indeed the successor of `T`.

```
1  TreeSuccessor(T):
2      if T.right != NIL:
3          return SearchMin(T.right)
4
5      else:
6          child = T
7          parent = child.parent
8          while (parent != NIL) and (child == parent.right):
9              child = parent
10             parent = child.parent
11
12         return parent
```

With the same BST, let:
- `T1` be the node with key `15`;
- `T2` be the node with key `11`; and
- `T3` be the node with key `20`.

![[bst-1.png|419]]

**Case 1 (Has right child): `TreeSuccessor(T1)`** (key $=$ `15`)
- Since `T1` has a right child, we simply call `SearchMin(T1.right)`, which returns the node with key `17`.

**Case 2a (No right child, has successor): `TreeSuccessor(T2)`** (key $=$ `11`)

```
5      else:
6          child = T
7          parent = child.parent
8          while (parent != NIL) and (child == parent.right):
9              child = parent
10             parent = child.parent
11
12         return parent
```

- On lines 6 and 7, we set `child = T2` and `parent = T2.parent` (node with key `7`).
- Since `T2` is its parent's right child, its parent's key must be $<$ `T2.key` $=$ `11` thanks to the BST property, so we update the pointers such that `child` is now the node with key `7`, and `parent` is the node with key `15`.
- Now, `child` is the left child of `parent`, and we return the node with key `15`, which is indeed `T2`'s successor.

**Case 2b (No right child, has no successor): `TreeSuccessor(T3)`** (key $=$ `20`)

```
5      else:
6          child = T
7          parent = child.parent
8          while (parent != NIL) and (child == parent.right):
9              child = parent
10             parent = child.parent
11
12         return parent
```

- On lines 6 and 7, we set `child = T3` and `parent = T3.parent` (node with key `15`).
- Since `T2` is its parent's right child, its parent's key must be $<$ `T3.key` $=$ `20` thanks to the BST property, so we update the pointers such that `child` is now the node with key `15`, and `parent` is `NIL`.
- Now, since `parent` $=$ `NIL`, we stop and return `NIL`, indicating that `T3` has no successor (indeed, the largest key in the BST *is* `20`).

In the `if` branch, `SearchMin` takes $O(h)$ time; in each step of `TreeSuccessor` in the `else` branch, we go up a single level, so in the worst case we traverse the entirety of the BST's height. In either case, `TreeSuccessor` takes $O(h)$ time.

##### `Successor` (Finding the successor of a key that *might not be in* the BST)

A generalisation would be to find the successor of some arbitrary key, which might not be in the BST in the first place. For instance, using the same BST, a call to `Successor(18)` should return the node with key `20`.

![[bst-1.png|419]]

The easy case would be if the `key` for which we are finding the successor already *is* in the BST—we can just set `r = Search(T, key)`, then call `TreeSuccessor(node)` to get the successor. In the more interesting case, `key` does not exist in the BST! At this point, we digress temporarily and look at `ModifiedSearch`, which *attempts* to search for the `key` until either it finds it, or it reaches a non-internal node:

```
1  ModifiedSearch(T, key):      
2      if (T == NIL) or (key == T.key):
3          return T
4      else if (T.left == NIL) or (T.right == NIL):   // Non-internal node found!
5          return T
6      else if key < T.key:
7          return ModifiedSearch(T.left, key)
8      else:
9          return ModifiedSearch(T.right, key)
```

For example:
- Tracing `ModifiedSearch(T, 12)`, we traverse down the left then right subtrees and terminate at the node with key `11`.
- Tracing `ModifiedSearch(T, 19)` brings us down the right then left subtrees, terminating at the node with key `17`.
- Tracing `ModifiedSearch(T, 21)` brings us all the way down the right, terminating at the node with key `20`.
- Tracing `ModifiedSearch(T, 0)` brings us all the way down the left, terminating at the node with key `6`.

---

Let's resume our discussion of `Successor` with the following lemma:

>[!info] Lemma
>If `key` is not in `T`, then `ModifiedSearch(T, key)` returns either the predecessor (i.e., the node with a key that is immediately smaller) or the successor of `key`.

Suppose `ModifiedSearch(T, key)` returns a node `r` with a key $>$ `key`, and that for the sake of contradiction, suppose that `r` is not the actual successor of `key`. Let the actual successor of `key` be `s`. We have that `key` $<$ `s.key` $<$ `r.key`. Then, there are three cases:

**Case 1: `s` is in a left subtree while `r` is in a right subtree**

![[successor-case-1.png|244]]

Then, since `s.key` $<$ `p.key`, we must have that `key` $<$ `p.key`. Therefore, upon reaching `p`, we must have searched in the left subtree and skipped `r` completely, which contradicts the assumption that `r` is returned.

**Case 2: `r` is the right child of `s`**

![[successor-case-2.png|265]]

Then, since `key` $<$ `s.key`, we would have search in `s.left`, again skipping `r` completely. Note that `s.left` must exist; otherwise, line 4 would mean that we terminate on `s`, which is not the case by our assumption that it is `r` that is returned. Hence, this case cannot occur either.

**Case 3: `r` is the parent of `s`**

![[successor-case-3.png|269]]

Then, since `key` $<$ `r.key`, we should have recursed left once again, which means we could not even have returned `r` in the first place. Thus, this case is also not possible.

In conclusion, all three cases reach a contradiction, and so our assumption that `r` is not the true successor of `key` is false. A similar argument can be used to show that if `r.key` $<$ `key`, then `r` is the true predecessor of `key`.

---

With that lemma, a call to `r = ModifiedSearch(T, key)` has two cases:

1. If `r.key` $>$ `key`, then by the lemma, `r` must be the true successor of `key`, so `TreeSuccessor(key)` should return `r` itself.

2. If `r.key` $\leq$ `key`, then either `r.key` $=$ `key` (i.e., `key` does actually exist in the BST and we found it), or `r.key` $<$ `key` (i.e., `r` is the predecessor of `key`):
	1. In the first case, we have already proven that `TreeSuccessor(r)` returns the successor of `key`.
	2. In the second case, since `r.key` is assumed to be the actual predecessor of `key`, this means that any other key has to be $>$ `key`. In particular, `TreeSuccessor(r)` is the node with the smallest key that is $>$ `r.key` and also $>$ `key`, so it must be the actual successor of `key` as well.
	3. Either way, we return `TreeSuccessor(r)`.

```
1  Successor(T, key):
2      r = ModifiedSearch(T, key)
3      if r.key > key:
4          return r
5      else:
6          return TreeSuccessor(r)
```

`ModifiedSearch` takes $O(h)$ time, and in the worst case, we call `TreeSuccessor`, which also takes $O(h)$ time. Hence, `Successor` itself takes $O(h)$ time as well.

---
#### Traversals

In this section, we discuss how to **traverse** a BST, i.e., displaying its keys certain sequences. Namely, we look at **in-order traversal**, **pre-order traversal** and **post-order traversal**:
- In *in-order traversal*, all the nodes in the left subtree are traversed, followed by the root itself, then all the nodes in the right subtree are traversed.
- In *pre-order traversal*, the root is visited first, followed by the left subtree, then the right subtree.
- In *post-order traversal*, the left subtree is traversed first, followed by the right subtree, then finally the root.

```
1  InOrderTraversal(T):
2      if T.left != NIL:
3          InOrderTraversal(T.left)
4
5      visit(T)
6
7      if T.right != NIL:
8          InOrderTraversal(T.right)
```

```
1  PreOrderTraversal(T):
2      visit(T)
3
4      if T.left != NIL:
5          PreOrderTraversal(T.left)
6
7      if T.right != NIL:
8          PreOrderTraversal(T.right)
```

```
1  PostOrderTraversal(T):
2      if T.left != NIL:
3          PostOrderTraversal(T.left)
4
5      if T.right != NIL:
6          PostOrderTraversal(T.right)
7
8      visit(T)
```

We shall illustrate just in-order traversal for the above tree:

![[bst-1.png|419]]

1. For the subtree rooted at `7`, we have `6 -> 7 -> 11 -> ...`.
2. Then, we visit the root, `6 -> 7 -> 11 --> 15 -> ...`.
3. Finally, for the subtree rooted at `20`, we have `6 -> 7 -> 11 --> 15 -> 17 -> 20`.

Pre-order traversal gives `15 -> 7 -> 6 -> 11 -> 20 -> 17`, while post-order traversal gives `6 -> 11 -> 7 -> 17 -> 20 -> 15`.

Since all three traversals visit each of the $n$ nodes exactly once, their running times are $O(n)$.

>[!todo] Level-order traversal
>Another type of traversal is **level-order traversal**, where the nodes are visited level by level. For the tree above, we get `15 -> 7 -> 20 -> 6 -> 11 -> 17`. However, its implementation involves *breadth-first search*, an algorithm that will be covered in a later chapter.

---
### Performance of BSTs

Here's a summary of the operations we've seen on BSTs so far, and their running times:
- `SearchMin`/`SearchMax`: Finding the node with the smallest/largest key; $O(h)$ time
- `Search`/`ModifiedSearch`: Searching for a node with the target `key`; $O(h)$ time
- `Insert`: Inserting a new node; $O(h)$ time
- `Delete`: Deleting a node; $O(h)$ time
- `TreeSuccessor`/`Successor`: Finding the successor of a node/key; $O(h)$ time
- `InOrderTraversal`/`PreOrderTraversal`/`PostOrderTraversal`: Traversing a BST; $O(n)$ time

We can see that most of the operations' running times depend on the height of the BST, but you might have noticed that this is not a one-to-one correspondence with the number of nodes! More specifically, two BSTs with the same number of nodes can have different structures, which gives them different heights:

![[tree-heights.png]]

For instance, both BSTs above have $5$ nodes, but the one of the left has a height of $4$ while the one on the right only has a height of $2$. In terms of the BST operations, most of them would perform roughly twice as fast on the BST on the right! In fact, the BST on the left is almost like an array, where we examine each element one by one, and does not make good use of the BST property.

Hence, for BSTs to be "useful", we would ideally like a BST that looks somewhat "similar" to the one on the right; in more technical terminology, we want a **height-balanced** BST—a BST where the left and right subtrees' heights are not "too far" apart. We will look at height-balanced BSTs more closer in the next chapter.

---
### Summary

A binary search tree is a tree where the nodes in the left subtree have keys that are $\leq$ (or $<$) than the key of the root node, and the nodes in the right subtree have keys that are $\geq$ (or $>$) than the key of the root node (i.e., the BST property).

Most of the BST operations have running times that are dependent on the height of the tree, and height-balanced trees improve the performance of these operations.