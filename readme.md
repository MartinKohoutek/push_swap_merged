# Proof of the Time Complexity of the Medium Algorithm

Let us define:

- `n` – the number of input elements,
- `c` – the chunk size,
- `p` – the number of elements already pushed to stack B.

The chunk size used by our algorithm is:

$$
c = \left\lfloor \frac{3\lfloor\sqrt n\rfloor}{2} \right\rfloor
$$

Therefore:

$$
c = \Theta(\sqrt n)
$$

The algorithm consists of two phases.

## 1. Phase: Pushing elements from A to B

During each iteration, we work with the rank interval:

$$
[p,\ p+c-1]
$$

For each element at the top of A:

- If its rank belongs to the current interval, we execute `PB`.
- If its rank is smaller than `p`, we execute `PB + RB`.
- Otherwise, we execute `RA`.

After each `PB`, we increment `p` by one.

The total number of `PB` operations is exactly `n`.

In the worst case, the number of rotations (`RA`) in successive chunks is bounded by:

$$
n-c,\quad n-2c,\quad n-3c,\quad \ldots
$$

The number of chunks is:

$$
k = \left\lceil \frac nc \right\rceil
$$

Therefore, the total number of `RA` operations is bounded by:

$$
RA \le \sum_{i=1}^{k-1}(n-ic)
$$

This is an arithmetic series whose sum is:

$$
RA = O\left(\frac{n^2}{c}\right)
$$

Including the `PB` operations:

$$
T_A(n) = O\left(n+\frac{n^2}{c}\right)
$$

Since $c=\Theta(\sqrt n)$:

$$
\boxed{T_A(n)=O(n\sqrt n)}
$$

## 2. Phase: Pushing elements from B back to A

In this phase, we repeatedly find the maximum element in B, rotate it to the top, and execute `PA`.

During the first phase:

- Elements with ranks smaller than `p` are moved using `PB + RB` to the bottom of B.
- Elements with ranks from `p` to `p+c-1` are moved using `PB` to the top of B.

This creates a structure in B where smaller ranks are positioned towards the bottom, while newer, larger ranks are positioned towards the top.

Since we always work with intervals of at most `c` ranks, the maximum remaining element is located at most `c-1` positions from either the top or the bottom of B.

Therefore, extracting each maximum requires at most:

$$
c-1
$$

rotations (`RB` or `RRB`), followed by one `PA` operation.

Since all `n` elements must be extracted:

$$
T_B(n) \le n(c-1)+n
$$

$$
T_B(n) \le nc
$$

Consequently:

$$
\boxed{T_B(n)=O(n\sqrt n)}
$$

## 3. Overall Complexity

The total number of operations is the sum of both phases:

$$
T(n)=T_A(n)+T_B(n)
$$

$$
T(n)=O(n\sqrt n)+O(n\sqrt n)
$$

The resulting asymptotic upper bound is:

$$
\boxed{T(n)=O(n\sqrt n)}
$$

Therefore, the Medium algorithm has an asymptotic upper bound of $O(n\sqrt n)$ in terms of Push_swap operations.
