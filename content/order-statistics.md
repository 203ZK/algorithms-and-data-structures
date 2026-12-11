---
title: "Chapter 7: Order Statistics"
---
### Introduction

In the previous chapter, we analysed the best-case running time of quicksort of $O(n \log n)$, which involves [[quicksort#Choosing a Pivot|partitioning the array on its median]]. In this chapter, we take a look at how to *find* the median in the first place—or more generally, how to find the $i^{\text{th}}$ smallest element in an array.

---
### Order Statistics

The $i^{\text{th}}$ smallest element in a sample is also known as the $i^{\text{th}}$ **order statistic**, denoted $x_{(i)}$. To find it, we have the following `Select` procedure:

```
1  Select(A, start, end, i):
2     if start == end:
3         return A[start]
4     else:
5         Choose pivot index pIdx
6         p = Partition(A, start, end, pIdx)
7         q = p - start + 1
7         if i == q:
8             return A[p]
9         else if i < q:
10            return Select(A, start, p - 1, i)
11        else:
12            return Select(A, p + 1, end, i - p)
```

The intuition is this:
- After partitioning by `pIdx`, we have the subarray `A[start..end]` split into two partitions, the partition whose elements are $\leq$ `A[p]` and the partition whose elements are $>$ `A[p]`.
- While we do not know which partition $x_{(i)}$ is in, we do know for sure that `A[p]` is $x_{(p)}$. Now, let `q = p - start + 1`, such that if we are looking at a subarray `A[start..end]` (where `start` is not necessarily `1` and `end` is not necessarily `n`), `q` gives us the order statistic of `A[p]` within `A[start..end]`, as opposed to its order statistic within the entire `A[1..n]` itself.
- Then, if $i = q$, we can simply return `A[p]` itself (not `A[q]`, because `q` is the rank within the subarray; we want to use the index within the original `A`).
- However, if $i < q$, then $x_{(i)}$ is $\leq$ `A[p]`, and so we still look for the $p^{\text{th}}$ order statistic in the lower partition (i.e., in `A[start..(p - 1)]`).
- Otherwise, we have $i > q$, then $x_{(i)}$ $>$ `A[p]`, so we look for the $(i - p)^{\text{th}}$ order statistic instead, in the upper partition (i.e., in `A[(p + 1)..end]`).

Let's step through this with the array `A = [19, 22, 13, 6, 9, 8]` and `i = 4` (i.e., finding the $4^{\text{th}}$ order statistic), assuming for now that we always take the last element of the subarray as the pivot (i.e., `pIdx = end`):

| `start` | `end` | Subarray `A[start..end]` | `i` | Partitioned `A`         | `p` | `q`       | New `start` | New `end` | New `i` |
| ------- | ----- | ------------------------ | --- | ----------------------- | --- | --------- | ----------- | --------- | ------- |
| `1`     | `6`   | `[19, 22, 13, 6, 9, 8]`  | `4` | `[6, 8, 13, 22, 9, 19]` | `2` | `2`       | `3`         | `6`       | `2`     |
| `3`     | `6`   | `[_, _, 13, 22, 9, 19]`  | `2` | `[_, _, 9, 13, 19, 22]` | `5` | `3`       | `3`         | `4`       | `2`     |
| `3`     | `4`   | `[_, _, 9, 13, _, _]`    | `2` | `[_, _, 9, 13, _, _]`   | `4` | `2` (end) | -           | -         | -       |
Hence, the $4^{\text{th}}$ order statistic is `A[p]` $=$ `A[4]` $=$ `13`.

#### Analysis of `Select`

In the worst-case, consider finding the smallest element (i.e., $x_{(1)}$) on a sorted input, always choosing `A[end]` as the pivot. Then, each partition on line 6 returns `end` since `Partition` leaves `A[start..end]` unchanged each time. Therefore, the second branch where `i < q` is taken in all $n - 1$ calls to `Select`, until the base case where `start` $=$ `end` is reached. Since each call to `Partition` takes $O(n)$ time, the worst-case running time of `Select` is $O((n - 1) \cdot n) = O(n^2)$.

What if we used the "paranoid" strategy of picking the pivot? Namely, we pick a threshold `k` and repeatedly call `Partition` until we obtain a split as good as $kn : (1 - k)n$, where `n` $=$ `end - start + 1`:

```
1  ParanoidSelect(A, start, end, i, k):
2     if start == end:
3         return A[start]
4     else:
5         n = end - start + 1
6         p = 0
7
8         while (p < k * n) or (p > (1 - k) * n):
9             pIdx = random(1, n)
10            p = Partition(A, start, end, pIdx)
11        
12        q = p - start + 1
13        if i == q:
14            return A[p]
15        else if i < q:
16            return ParanoidSelect(A, start, p - 1, i, k)
17        else:
18            return ParanoidSelect(A, p + 1, end, i - p, k)
```

From the [[quicksort#A bit of probability|previous analysis]] of the expected number of iterations in the `while` loop, we know that there are $O(1)$ iterations, and therefore lines 8 to 10 have an expected $O(n)$ running time (thanks to `Partition` taking $O(n)$ time). Then, we have the following recurrence for the expected running time of `ParanoidSelect`:

$$
\begin{align*}
T(n) &\leq T((1 - k) \cdot n) + cn \\
	 &\leq T((1 - k)^2 \cdot n) + c(1 - k)n + cn \\
	 &\leq T((1 - k)^3 \cdot n) + c(1 - k)^2n + c(1 - k)n + cn \\
	 &\dots \\
	 &< cn \cdot \frac{1}{1 - (1 - k)} \\
	 &= \frac{c}{k} \cdot n \\
	 &= O(n)
\end{align*}
$$

Here, we used the following inequality to strictly bound the geometric series, with $r = 1 - k$:

$$1 + r + r^2 + \dots + r^n = \frac{1 - r^{n + 1}}{1 - r} < \frac{1}{1 - r}$$

Linking this back to the [[quicksort#Choosing a Pivot|analysis of quicksort]], we now know that we can *indeed* select the median with an average-case running time of $O(n)$, which gives an expected best-case running time of quicksort of $O(n \log n)$!

---
### Summary

We can select the $i^{\text{th}}$ order statistic on an array in an expected $O(n)$ time with `ParanoidSelect` (with a worst-case running time of $O(n^2)$ when using a fixed choice of the pivot). This gives quicksort an expected best-case running time of $O(n \log n)$ by choosing the median as the pivot in each recursive call.