---
title: "Chapter 6: Quicksort"
---
### Introduction

In this chapter, we turn our attention to a slightly more complicated sorting algorithm: **quicksort**. We say that it is more "complicated" not in the sense of its mechanism, but rather its implementation and analysis.

---
### Mechanism of Quicksort

At a high level, quicksort is yet another divide-and-conquer algorithm. First, we choose a **pivot** and partition the array `A` (for now, we assume that all elements are distinct) into two subarrays: `A[1..(p - 1)]` containing elements smaller than the pivot, and `A[(p + 1)..n]` containing elements larger than the pivot, with the pivot at some `A[p]`. Then, we recursively sort each subarray.

For now, we can write the pseudocode for quicksort as follows:

```
1  Quicksort(A, start, end):
2      if start < end:
3          Choose pivot index pIdx               // How?
4          p = Partition(A, start, end, pIdx)
5          Quicksort(A, start, p - 1)
6          Quicksort(A, p + 1, end)
```

All that is left is to implement the `Partition` procedure.

#### The `Partition` procedure

There are multiple ways to implement `Partition`. One possible implementation is as such:

```
1  Partition(A, start, end, pIdx):
2      pivot = A[pIdx]
3      Swap A[start] and A[pIdx]
4      low = start + 1
5      high = end + 1        // For comparison's sake, let A[high] be MAX_INT
6
7      while low < high:
8          while (A[low] <= pivot) and (low < high):
9              low = low + 1
10         while (A[high] > pivot) and (low < high):
11             high = high - 1
12         if low < high:
13             Swap A[low] and A[high]
14
15     Swap A[start] and A[low - 1]
16     return low - 1
```

Here's the intuition of this implementation:
- The goal is to keep everything to the left of `low` $\leq$ `pivot`, and keep everything to the right of `high` $>$ `pivot`.
- On line 3, we flush `pivot` to the start of the subarray first, leaving the rest of the array available for manipulation.
- On lines 4 and 5, we initialise `low` to `start + 1` and `high` to `end + 1`. `low` and `high` are the two pointers that indicate the bounds of the subarray currently being examined.
- On line 7, we enter a `while` loop that lasts as long as `low` $<$ `high`, i.e., there are still elements to be looked at.
- On lines 8 and 9, another `while` loop pushes `low` rightwards, to point to the first element that is $>$ `pivot`.
- Lines 10 and 11 achieve the same effect for `high`, such that it points to the first element that is $\leq$ `pivot`.
- On line 13, we swap `A[low]` (which is $>$ `pivot`) and `A[high]` (which is $\leq$ `pivot`) such that they belong to their respective halves (as per the goal).
- Finally, when the `while` loop terminates, we have `low` meeting `high` first, so `low` will be pointing to the first element (from the left) that is $>$ `pivot`. This means that `low - 1` points to the last element that is $\leq$ `pivot`.
- Finally, line 15 swaps `pivot` (currently at `A[start]`) to its correct position, `A[low - 1]`. Since `A[low - 1]` was previously $\leq$ `pivot`, this swap maintains the fact that it belongs to the left of `low`.

