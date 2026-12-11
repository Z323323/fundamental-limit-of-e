# The Fundamental Limit of e and Its Variants

This document proves three limits:

```math
\lim_{x \to \infty} \left(1 + \frac{1}{x}\right)^{x} = e, \qquad
\lim_{y \to \infty} \left(1 + \frac{a}{y}\right)^{y} = e^{a}, \qquad
\lim_{y \to \infty} \left(1 - \frac{a}{y}\right)^{y} = e^{-a}
```

## Definition of e

Throughout this document, $e$ is defined as the sum of the series

```math
e = \sum_{k = 0}^{\infty} \frac{1}{k!} = 1 + 1 + \frac{1}{2!} + \frac{1}{3!} + \frac{1}{4!} + \dots
```

> **Why does this sum give a finite number?** For $k \geq 1$, we have $k! = 1 \cdot 2 \cdot 3 \cdot \ldots \cdot k \geq 1 \cdot 2 \cdot 2 \cdot \ldots \cdot 2 = 2^{k - 1}$, because every factor from $2$ on is at least $2$. So $\frac{1}{k!} \leq \frac{1}{2^{k - 1}}$, and
>
> $$e \leq 1 + \left(1 + \frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \dots\right) = 1 + 2 = 3$$
>
> The terms are all positive, so the partial sums keep growing, but they never exceed $3$: hence they approach a finite limit, which is $e \approx 2.71828$.

We will also use the partial sums of the series:

```math
s_{m} = \sum_{k = 0}^{m} \frac{1}{k!}, \qquad s_{m} \leq e, \qquad \lim_{m \to \infty} s_{m} = e
```

## The Fundamental Limit

### Statement

```math
\lim_{x \to \infty} \left(1 + \frac{1}{x}\right)^{x} = e
```

The proof expands the power with the binomial theorem. This only makes sense when the exponent is a natural number, so we first prove the limit for natural numbers $n$ (Steps 1–4), and then extend it to every real $x$ (Step 5).

### Step 1: Expanding with the Binomial Theorem

For a natural number $n$, let

```math
a_{n} = \left(1 + \frac{1}{n}\right)^{n}
```

By the binomial theorem,

```math
a_{n} = \sum_{k = 0}^{n} \binom{n}{k} 1^{n - k} \left(\frac{1}{n}\right)^{k} = \sum_{k = 0}^{n} \frac{n!}{k!(n - k)!} \cdot \frac{1}{n^{k}} = \sum_{k = 0}^{n} \frac{1}{k!} \cdot \frac{n(n - 1)(n - 2) \cdots (n - k + 1)}{n^{k}}
```

where we used $\frac{n!}{(n - k)!} = n(n - 1)(n - 2) \cdots (n - k + 1)$, a product of $k$ factors.

Now the key observation: the numerator has **$`k`$ factors** and the denominator $n^{k} = n \cdot n \cdot \ldots \cdot n$ has **$`k`$ factors** too. So we can pair them one by one, the first factor of the numerator with the first $n$, the second with the second $n$, and so on:

```math
\frac{n(n - 1)(n - 2) \cdots (n - k + 1)}{n \cdot n \cdot n \cdots n} = \frac{n}{n} \cdot \frac{n - 1}{n} \cdot \frac{n - 2}{n} \cdots \frac{n - k + 1}{n} = 1 \cdot \left(1 - \frac{1}{n}\right) \cdot \left(1 - \frac{2}{n}\right) \cdots \left(1 - \frac{k - 1}{n}\right)
```

Writing out the terms for $k = 0, 1, 2, 3, \dots, n$ (for $k = 0$ the product has no factors, so it equals $`1`$), we get

```math
a_{n} = 1 + 1 + \frac{1}{2!}\left(1 - \frac{1}{n}\right) + \frac{1}{3!}\left(1 - \frac{1}{n}\right)\left(1 - \frac{2}{n}\right) + \dots + \frac{1}{n!}\left(1 - \frac{1}{n}\right)\left(1 - \frac{2}{n}\right) \cdots \left(1 - \frac{n - 1}{n}\right)
```

### Step 2: Why We Cannot Just Take the Limit Term by Term

As $n \to \infty$, every factor $1 - \frac{j}{n}$ tends to $1$, so the term with index $k$ tends to $\frac{1}{k!}$. It is very tempting to conclude immediately that

```math
\lim_{n \to \infty} a_{n} = 1 + 1 + \frac{1}{2!} + \frac{1}{3!} + \dots = e
```

The result is correct, but this step alone **is not a proof**. The number of terms in $a_{n}$ is $n + 1$, so it grows together with $n$, and in that case the limit of the sum is not necessarily the sum of the limits.

> **A counterexample.** Consider the sum of $n$ terms, all equal to $\frac{1}{n}$:
>
> $$b_{n} = \underbrace{\frac{1}{n} + \frac{1}{n} + \dots + \frac{1}{n}}_{n \text{ terms}} = 1$$
>
> Each term tends to $0$, but $b_{n} = 1$ for every $n$, so its limit is $1$, not $0 + 0 + \dots = 0$.

So we need to squeeze $a_{n}$ between two bounds that both tend to $e$.

### Step 3: Upper Bound

For $0 \leq j < n$, every factor $1 - \frac{j}{n}$ lies between $0$ and $1$, so every product of such factors lies between $0$ and $1$ too. Therefore each term of $a_{n}$ is at most the corresponding $\frac{1}{k!}$:

```math
a_{n} \leq \sum_{k = 0}^{n} \frac{1}{k!} = s_{n} \leq e
```

### Step 4: Lower Bound

Fix a natural number $m$ and take $n \geq m$. All the terms of $a_{n}$ are non-negative, so if we drop the terms with $k > m$ the sum can only get smaller:

```math
a_{n} \geq \sum_{k = 0}^{m} \frac{1}{k!}\left(1 - \frac{1}{n}\right)\left(1 - \frac{2}{n}\right) \cdots \left(1 - \frac{k - 1}{n}\right)
```

Now the right-hand side has a **fixed** number of terms, $m + 1$, which does not depend on $n$. For a finite sum with a fixed number of terms, the limit of the sum **is** the sum of the limits, so as $n \to \infty$ the right-hand side tends to $s_{m}$.

Now take any small number $\varepsilon > 0$. Since $s_{m} \to e$, we can choose $m$ large enough that $s_{m} > e - \varepsilon$. Since the right-hand side above tends to $s_{m}$, for $n$ large enough it is greater than $e - \varepsilon$ too. Together with Step 3, for every $n$ large enough,

```math
e - \varepsilon < a_{n} \leq e
```

Since $\varepsilon$ can be as small as we like, this means exactly that

```math
\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^{n} = e
```

### Step 5: From Natural Numbers to Real Numbers

Let $x \geq 1$ be a real number and let $n$ be its integer part, so that $n \leq x < n + 1$ and $\frac{1}{n + 1} < \frac{1}{x} \leq \frac{1}{n}$. All the bases below are greater than $1$, so a power gets bigger when either the base or the exponent gets bigger. Hence

```math
\left(1 + \frac{1}{n + 1}\right)^{n} < \left(1 + \frac{1}{x}\right)^{x} < \left(1 + \frac{1}{n}\right)^{n + 1}
```

Both bounds tend to $e$ as $x \to \infty$, which makes $n \to \infty$ too:

```math
\left(1 + \frac{1}{n + 1}\right)^{n} = \frac{\left(1 + \frac{1}{n + 1}\right)^{n + 1}}{1 + \frac{1}{n + 1}} \to \frac{e}{1} = e, \qquad
\left(1 + \frac{1}{n}\right)^{n + 1} = \left(1 + \frac{1}{n}\right)^{n} \cdot \left(1 + \frac{1}{n}\right) \to e \cdot 1 = e
```

Since $\left(1 + \frac{1}{x}\right)^{x}$ is squeezed between two quantities that both tend to $e$, it tends to $e$ as well (squeeze theorem).

<p align="right">□</p>

## A Preliminary Result: The Limit at Minus Infinity

The next proofs also need the same limit when the variable tends to $-\infty$:

```math
\lim_{t \to -\infty} \left(1 + \frac{1}{t}\right)^{t} = e
```

### Proof

Let $t = -s$, so that $t \to -\infty$ exactly when $s \to +\infty$. Then

```math
\left(1 + \frac{1}{t}\right)^{t} = \left(1 - \frac{1}{s}\right)^{-s} = \left(\frac{s - 1}{s}\right)^{-s} = \left(\frac{s}{s - 1}\right)^{s} = \left(1 + \frac{1}{s - 1}\right)^{s}
```

where the last step uses $\frac{s}{s - 1} = \frac{(s - 1) + 1}{s - 1} = 1 + \frac{1}{s - 1}$. Splitting the exponent as $s = (s - 1) + 1$:

```math
\left(1 + \frac{1}{s - 1}\right)^{s} = \left(1 + \frac{1}{s - 1}\right)^{s - 1} \cdot \left(1 + \frac{1}{s - 1}\right)
```

As $s \to +\infty$, also $s - 1 \to +\infty$, so by the fundamental limit the first factor tends to $e$, while the second tends to $1$. Hence the product tends to $e$.

<p align="right">□</p>

## The Limit of e to the Power of a

### Statement

For every real number $a$,

```math
\lim_{y \to \infty} \left(1 + \frac{a}{y}\right)^{y} = e^{a}
```

### Proof

If $a = 0$, the expression is $1^{y} = 1 = e^{0}$ for every $y$, and there is nothing to prove.

If $a \neq 0$, let

```math
t = \frac{y}{a} \quad \text{i.e.} \quad y = a t, \qquad \frac{a}{y} = \frac{1}{t}
```

so that

```math
\left(1 + \frac{a}{y}\right)^{y} = \left(1 + \frac{1}{t}\right)^{a t} = \left[\left(1 + \frac{1}{t}\right)^{t}\right]^{a}
```

Now **the sign of $a$ decides where $t$ goes** as $y \to +\infty$:

- if $a > 0$, then $t = \frac{y}{a} \to +\infty$, and the expression in square brackets tends to $e$ by the fundamental limit;
- if $a < 0$, then $t = \frac{y}{a} \to -\infty$, and the expression in square brackets tends to $e$ by the preliminary result above.

In both cases the expression in square brackets tends to $e$. Since raising to the power $a$ is a continuous operation on positive numbers (a small change in the base produces a small change in the result), we can move the limit inside the power:

```math
\lim_{y \to \infty} \left(1 + \frac{a}{y}\right)^{y} = \left[\lim_{t \to \pm\infty} \left(1 + \frac{1}{t}\right)^{t}\right]^{a} = e^{a}
```

<p align="right">□</p>

## The Limit of e to the Power of Minus a

### Statement

For every real number $a$,

```math
\lim_{y \to \infty} \left(1 - \frac{a}{y}\right)^{y} = e^{-a}
```

### Proof

Since $1 - \frac{a}{y} = 1 + \frac{-a}{y}$, this is the previous limit with $-a$ in place of $a$. The previous limit holds for **every** real number, including $-a$, so

```math
\lim_{y \to \infty} \left(1 - \frac{a}{y}\right)^{y} = \lim_{y \to \infty} \left(1 + \frac{-a}{y}\right)^{y} = e^{-a}
```

<p align="right">□</p>
