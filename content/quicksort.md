---
title: "Chapter 6: Quicksort"
---
### Introduction

In this chapter, we turn our attention to a slightly more complicated sorting algorithm: **quicksort**. It is more "complicated" not in the sense of its mechanism, but rather its implementation and analysis.

---
### Mechanism of Quicksort

At a high level, quicksort is yet another divide-and-conquer algorithm. First, we choose a **pivot** and partition the array `A` into two subarrays: `A[1..(p - 1)]` containing elements smaller than the pivot, and `A[(p + 1)..n]` containing elements larger than the pivot, with the pivot at some `A[p]`. Then, we recursively sort each subarray.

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
8          while A[low] <= pivot:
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
- Finally, when the `while` loop terminates, we have `low` meeting `high`, so `low` will be pointing to the first element (from the left) that is $>$ `pivot`. This means that `low - 1` points to the last element that is $\leq$ `pivot`.
- Finally, line 15 swaps `pivot` (currently at `A[start]`) to its correct position, `A[low - 1]`. Since `A[low - 1]` was previously $\leq$ `pivot`, this swap maintains the fact that it belongs to the left of `low`.

Let's step through this procedure on `A = [22, 1, 15, 40, 32, 10, 8, 11, 12]`, calling `Partition(A, 1, 9, 9)` (i.e., using the last index `pIdx = 9` as the pivot). Line 3 swaps `A[1]` with `A[9]`, producing `[12, 1, 15, 40, 32, 10, 8, 11, 22]`. Then, we initialise `low = 2` and `end = 10`. Comparing against `pivot = A[9]` $=$ `12`:

| `low` | `high` | `A[low]` | `A[high]` | `A[low]` $\leq$ `pivot`? | `A[high]` $>$ `pivot`? | New `low` | New `high` |
| ----- | ------ | -------- | --------- | ------------------------ | ---------------------- | --------- | ---------- |
| `2`   |        | `1`      |           | Yes                      |                        | `3`       |            |
| `3`   |        | `15`     |           | **No**                   |                        |           |            |
|       | `10`   |          | `MAX_INT` |                          | Yes                    |           | `9`        |
|       | `9`    |          | `22`      |                          | Yes                    |           | `8`        |
|       | `8`    |          | `11`      |                          | **No**                 |           |            |

First swap: `[12, 1, 15, 40, 32, 10, 8, 11, 22]` $\to$ `[12, 1, 11, 40, 32, 10, 8, 15, 22]`

| `low` | `high` | `A[low]` | `A[high]` | `A[low]` $\leq$ `pivot`? | `A[high]` $>$ `pivot`? | New `low` | New `high` |
| ----- | ------ | -------- | --------- | ------------------------ | ---------------------- | --------- | ---------- |
| `3`   |        | `11`     |           | Yes                      |                        | `4`       |            |
| `4`   |        | `40`     |           | **No**                   |                        |           |            |
|       | `8`    |          | `15`      |                          | Yes                    |           | `7`        |
|       | `7`    |          | `8`       |                          | **No**                 |           |            |
Second swap: `[12, 1, 11, 40, 32, 10, 8, 15, 22]` $\to$ `[12, 1, 11, 8, 32, 10, 40, 15, 22]`

| `low` | `high` | `A[low]` | `A[high]` | `A[low]` $\leq$ `pivot`? | `A[high]` $>$ `pivot`? | New `low` | New `high` |
| ----- | ------ | -------- | --------- | ------------------------ | ---------------------- | --------- | ---------- |
| `4`   |        | `8`      |           | Yes                      |                        | `5`       |            |
| `5`   |        | `32`     |           | **No**                   |                        |           |            |
|       | `7`    |          | `40`      |                          | Yes                    |           | `6`        |
|       | `6`    |          | `10`      |                          | **No**                 |           |            |
Third swap: `[12, 1, 11, 8, 32, 10, 40, 15, 22]` $\to$ `[12, 1, 11, 8, 10, 32, 40, 15, 22]`

At this point, since `A[low]` $=$ `10` $<$ `12` $=$ `pivot`, we increment `low` to `6`. Then, since `low` $\not \lt$ `high` $=$ `6`, we terminate from the loop. Finally, we swap `A[start]` $=$ `12` and `A[low - 1]` $=$ `A[5]` $=$ `10` to obtain the final partitioned array `[10, 1, 11, 8, 12, 32, 40, 15, 22]`. Notice how everything to the left of index `5` (i.e., `[10, 1, 11, 8]`) is less than `pivot`, while everything to the right of index `5` (i.e., `[32, 40, 15, 22]`) is greater than `pivot`.

Using the following loop invariant on the `while` loop on lines 7 to 13, we can prove that the above implementation of `Partition` indeed partitions the array correctly:

>[!quote] Loop invariant for `Partition`
>At the start of each iteration of the loop, we have:
>- All elements in `A[(start + 1)..(low - 1)]` $\leq$ `pivot`;
>- All elements in `A[high..(end + 1)]` $>$ `pivot`.

>[!info]- Proof of loop invariant for `Partition`
>1. **Initialisation**: Prior to the first iteration of the loop, we have `A[(start + 1)..(low - 1)]` $=$ `A[(start + 1)..((start + 1) - 1)]` $=$ `A[(start + 1)..start]` which is empty, so all elements in `A[(start + 1)..(low - 1)]` are vacuously $\leq$ `pivot`. Also, `A[high..(end + 1)]` $=$ `A[(end + 1)..(end + 1)]` which contains just the sentinel `MAX_INT`, so all elements in `A[high..(end + 1)]` are $>$ `pivot`.<br></br>
>2. **Maintenance**: Suppose that at the start of an iteration, we have that all elements in `A[(start + 1)..(low - 1)]` $\leq$ `pivot` and all elements in `A[high..(end + 1)]` $>$ `pivot`.
>	- (A) In the first `while` loop, observe that `low` can never exceed `high` since `A[high]` $>$ `pivot`, and the loop breaks the moment `A[low]` $>$ `pivot`. Then, each iteration sees `A[low]` $\leq$ `pivot` and increments `low`, leaving all elements in `A[(start + 1)..(low - 1)]` $\leq$ `pivot` upon termination, with `A[low]` $>$ `pivot`.
>	- (B) In the second `while` loop, each iteration sees `A[high]` $>$ `pivot` and decrements `high`, leaving all elements in `A[(high + 1)..(end + 1)]` $>$ `pivot`. When it terminates, either `A[high]` $\leq$ `pivot` with `low` $<$ `high`, or `A[high]` $>$ `pivot` with `low` $=$ `high`.
>	- (C) In the first case, line 13 swaps `A[low]` and `A[high]`, placing `A[high]` (which is $\leq$ `pivot`) in position `A[low]` and placing `A[low]` (which is $>$ `pivot`) in position `A[high]`. Now, `A[(start + 1)..(low - 1)]` is unchanged, so the first part of the invariant is maintained; meanwhile, with both `A[high]` $>$ `pivot` after the swap, and that all elements in `A[(high + 1)..(end + 1)]` are $>$ `pivot`, we have that all elements in `A[high..(end + 1)]` itself are $>$ `pivot`, maintaining the second part of the invariant.
>	- (D) In the second case, we exit the main `while` loop mid-iteration. Since we already have that all elements in `A[(high + 1)..(end + 1)]` are $>$ `pivot`, and we also have that `A[high]` $>$ `pivot`, we have that all elements in `A[high..(end + 1)]` are $>$ `pivot`. From the point (A), we also have the first part of the invariant maintained.<br></br>
>3. **Termination**: Upon exiting the loop:
>	- We have that all elements in `A[(start + 1)..(low - 1)]` are $\leq$ `pivot` thanks to the first part of the invariant. Since `A[start]` $=$ `pivot` itself, all elements in `A[start..(low - 1)]` are $\leq$ `pivot`. Swapping `A[start]` and `A[low - 1]` on line 15 maintains this property, with the `pivot` being in position `A[low - 1]`.
>	- From point (D), we have that all elements in `A[high..(end + 1)]` are $>$ `pivot`. Since `low` $=$ `high` upon termination, we have that all elements in `A[low..(end + 1)]` are $>$ `pivot`.
>	- Hence, the returned index of `low - 1` correctly partitions `A`.

#### `Partition`: An alternative implementation

Alternatively, we could perform a three-way partitioning of `A`, splitting the array into four segments:
1. `A[1..less]`: Elements that are strictly $<$ `pivot`
2. `A[(less + 1)..eq]`: Elements that are $=$ `pivot`
3. `A[(eq + 1)..prog]`: Remaining elements to be processed
4. `A[(prog + 1)..end]`: Elements that are strictly $>$ `pivot`

```
1  3WayPartition(A, start, end, pIdx):
2      pivot = A[pIdx]
3      less = start - 1
4      eq = start - 1
5      prog = end
6
7      while eq < prog:
8          key = A[eq + 1]
9          
10         if key < pivot:
11             less = less + 1
12             Swap A[less] and A[eq + 1]
13             eq = eq + 1
14         else if key == pivot:
15             eq = eq + 1
16         else if key > pivot:
17             Swap A[eq + 1] and A[prog]
18             prog = prog - 1             
20
21     return eq
```

Running `3WayPartition(A, 1, 9, 9)` on `A = [2, 6A, 9A, 4, 5, 6B, 9B, 3, 6C]` with `pivot = A[9]` $=$ `6`:

| `less` | `eq` | `prog` | $<$ `pivot` region | $=$ `pivot` region | "In progress" region               | $>$ `pivot` region | `key` |
| ------ | ---- | ------ | ------------------ | ------------------ | ---------------------------------- | ------------------ | ----- |
| `0`    | `0`  | `9`    | `[]`               | `[]`               | `[2, 6A, 9A, 4, 5, 6B, 9B, 3, 6C]` | `[]`               | `2`   |
| `1`    | `1`  | `9`    | `[2]`              | `[]`               | `[6A, 9A, 4, 5, 6B, 9B, 3, 6C]`    | `[]`               | `6A`  |
| `1`    | `2`  | `9`    | `[2]`              | `[6A]`             | `[9A, 4, 5, 6B, 9B, 3, 6C]`        | `[]`               | `9A`  |
| `1`    | `2`  | `8`    | `[2]`              | `[6A]`             | `[6C, 4, 5, 6B, 9B, 3]`            | `[9A]`             | `6C`  |
| `1`    | `3`  | `8`    | `[2]`              | `[6A, 6C]`         | `[4, 5, 6B, 9B, 3]`                | `[9A]`             | `4`   |
| `2`    | `4`  | `8`    | `[2, 4]`           | `[6C, 6A]`         | `[5, 6B, 9B, 3]`                   | `[9A]`             | `5`   |
| `3`    | `5`  | `8`    | `[2, 4, 5]`        | `[6A, 6C]`         | `[6B, 9B, 3]`                      | `[9A]`             | `6B`  |
| `3`    | `6`  | `8`    | `[2, 4, 5]`        | `[6A, 6C, 6B]`     | `[9B, 3]`                          | `[9A]`             | `9B`  |
| `3`    | `6`  | `7`    | `[2, 4, 5]`        | `[6A, 6C, 6B]`     | `[3]`                              | `[9B, 9A]`         | `3`   |
| `4`    | `7`  | `7`    | `[2, 4, 5, 3]`     | `[6C, 6B, 6A]`     | `[]`                               | `[9B, 9A]`         | (end) |
The final partitioned array is `[2, 4, 5, 3, 6C, 6B, 6A, 9B, 9A]`, with the pivot index `7` returned.

>[!quote] Loop invariant for `3WayPartition`
>At the start of each iteration of the loop on lines 7 to 19, we have:
>- `A[start..less]` containing elements that are strictly $<$ `pivot`
>- `A[(less + 1)..eq]` containing elements that are $=$ `pivot`
>- `A[(eq + 1)..prog]` containing the remaining elements to be processed
>- `A[(prog + 1)..end]` containing elements that are strictly $>$ `pivot`

>[!info]- Proof of loop invariant for `3WayPartition`
>1. **Initialisation**: Before the first iteration of the loop, we have `less = start - 1`, `eq = start - 1` and `prog = end`. Hence, `A[start..less]` $=$ `A[start..(start - 1)]`, `A[(less + 1)..eq]` $=$ `A[start..(start - 1)]` and `A[(prog + 1)..end]` $=$ `A[(end + 1)..end]` are all empty, since no elements have been processed yet. Meanwhile, all the elements reside in `A[(eq + 1)..prog]` $=$ `A[start..end]`, which is the entire array itself.<br></br>
>2. **Maintenance**: Suppose that at the start of an iteration, all four parts of the invariant hold. There are three cases:
>	- Case 1: `key` $<$ `pivot`. Before the branch executes, let `A[less + 1]` be `old` $=$ `pivot`. On line 12, swapping `A[less + 1]` and `A[eq + 1]` places `key` in position `less + 1` and places `old` in position `eq + 1`. Then, `eq` is incremented. By the first part of the invariant, `A[1..(less + 1)]` now contains elements $<$ `pivot` (with `key` being the newly inserted element) and by the second part of the invariant, `A[((less + 1) + 1)..(eq + 1)]` $=$ `A[(less + 2)..(eq + 1)]` now contains elements $=$ `pivot` (with `old` now in the last position). There is now one fewer element to be processed thanks to `eq` being incremented, maintaining the third part of the invariant. `A[(prog + 1)..end]` remains untouched.
>	- Case 2: `key` $=$ `pivot`. On line 15, incrementing `eq` simply expands `A[(less + 1)..eq]` to the right to include `A[eq + 1]` $=$ `pivot` and shrinks `A[(eq + 1)..prog]` to `A[(eq + 2)..prog]`, such that there is one fewer element to be processed; this maintains the second and third parts of the invariant. `A[1..less]` and `A[(prog + 1)..end]` remain untouched.
>	- Case 3: `key` $>$ `pivot`. Before the branch executes, let `A[prog]` be `old`. On line 17, swapping `A[eq + 1]` and `A[prog]` places `A[prog]` in position `eq + 1` and places `key` in position `A[prog]`. Line 18 decrements `prog`. Now, by the fourth part of the invariant, `A[(prog - 1)..end]` contains elements $>$ `pivot` (with `key` being inserted at the front) and `eq` is **not** incremented, leaving `A[(eq + 1)..prog]` containing the elements to be processed (by the third part of the invariant, since `old` has not been processed before this iteration anyway, placing it in position `eq + 1` has no effect); these maintain the third and fourth parts of the invariant. `A[1..less]` and `A[(less + 1)..eq]` remain untouched.<br></br>
>3. **Termination**: Upon the termination of the loop, we have `eq` $=$ `prog`, so `A[(eq + 1)..prog]` is empty and there are no more elements to be processed. By the second part of the invariant, returning `eq` gives the index of the last element that is $=$ `pivot`. The array is now correctly partitioned by concatenating the four segments in the invariant.

#### Analysis of `Partition`/`3WayPartition`

Essentially, both `Partition` and `3WayPartition` process each of the `n` $=$ `end - start + 1` elements once, each time performing a constant number of comparisons. Hence, both implementations take $O(n)$ time.

---
### Choosing a Pivot

Here is the pseudocode of `Quicksort` once again:

```
1  Quicksort(A, start, end):
2      if start < end:
3          Choose pivot index pIdx               // How?
4          p = Partition(A, start, end, pIdx)
5          Quicksort(A, start, p - 1)
6          Quicksort(A, p + 1, end)
```

What about the running time of quicksort? Hopefully, you would be able to intuit that the choice of the pivot on line 3 plays large role in the running time of the algorithm.

Consider the situation where each time the pivot is chosen, we pick the largest element of `A[start..end]`, such that after partitioning, we have `p` $=$ `end`, leaving all remaining `end - start - 2` elements in `A[start..(p - 1)]` and no elements in `A[(p + 1)..end]`. Such an unfortunate case would make approximately `n` $=$ `end - start + 1` calls to `Quicksort` (ignoring the calls on line 6 where the subarray is empty). Each time, `Partition` would take $O(n)$ time, giving us the following recurrence:

$$
\begin{align*}
T(n) &\leq T(n - 1) + cn \\
     &\leq T(n - 2) + c \cdot (n - 1) + cn \\
     &\leq \dots \\
     &\leq c \cdot 1 + c \cdot 2 + \dots + c \cdot (n - 1) + cn \\
     &= c \cdot (1 + 2 + \dots + n) \\
     &= c \cdot \frac{n(n + 1)}{2}
\end{align*}
$$

From this, we get a worst-case running time of $T(n) = O(n^2)$. In fact, using any *fixed* index as `pIdx`, we can always craft an input such that `Quicksort` behaves this way, i.e., with the worst-case running time of $O(n^2)$.

Therefore, we need to find something better. Consider somehow being able to select the median of the array at each call. Then, each recursive call to `Quicksort` on lines 5 and 6 handles approximately half the array and takes $T(n/2)$ each (still with $O(n)$ from `Partition`):

$$
T(n) = 2T(n/2) + O(n)
$$

This is the same recurrence as in the [[sorting#Analysis of `MergeSort`|analysis of merge sort]], which gives a best-case running time of $O(n \log n)$. However, this skips over a tricky question: how can we pick the median (or at least something that partitions close enough to half and half) efficiently (i.e., in $O(n)$ time, at least as fast as `Partition` itself)? To achieve this, we examine the `Quickselect` procedure in the next chapter.

---
### `ParanoidQuicksort`

If we permit ourselves to be a little more creative, we can implement a more "paranoid" version of quicksort—`ParanoidQuicksort(A, start, end, k)`, where `k` is a fraction between `0` and `0.5`. In this version, we aim to achieve a split *at least* as good as `k` $\cdot$ `n` and `(1 - k)` $\cdot$ `n`. For example, if `k` $=$ `0.2`, then we want to repeatedly try a pivot index and see if it partitions `A` into at least a $0.2n : 0.8n$ split (where a "better" split could be a $0.3n : 0.7n$ split instead), before continuing to recursively call `ParanoidQuicksort` on the partitioned subarrays. 

