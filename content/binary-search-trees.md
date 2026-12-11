---
title: "Chapter 8: Binary Search Trees"
---
### Introduction

So far, we have looked at sorting using *arrays*, which are ordered and have a fixed size. While they support fast lookups and insertions (i.e., finding and assigning `A[i]` take $O(1)$ time), they have no other perks: insertions and deletions do not maintain any sorted-ness of the elements; it is difficult to add more elements or remove elements without dynamic resizing, and searching for an element is slow, taking $O(n)$ time.

In most contexts, we would want a data structure that supports these additional features and supports them *better*. In the next few chapters, we turn our attention to **binary search trees** and its variants, and see how they perform with respect to these requirements.

---
### What Are Binary Search Trees (BSTs)?

First, let's define a **tree**.

>[!abstract] Graphs
>A **graph** is a data structure consisting of **nodes** (also known as **vertices**, in a more abstract sense) and **edges**. In general, nodes contain **values**, and edges connect nodes (either between two nodes, or connecting a node to itself). Edges can be **undirected** (i.e., no distinction between going from node $A$ to node $B$ and going from node $B$ to node $A$), or **directed**.

>[!abstract] Trees
>A **tree** is a type of graph that satisfies the following conditions:
>- 