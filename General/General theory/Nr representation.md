#theory

Computer memory = sequence of cells (bits) w/ values $\in \{0,1\}$.

> Rmk: Computer can process != info types (data + interpretation) ⇒ need to know the encoding to read/write != data types

## $\mathbb{N}_0$

$n$ bits => $0 \le x \le 2^n - 1$ in binary ($x > 2^n - 1$ => overflow error)

## $\mathbb{Z}$

1. Leftmost bit = sign: $0 = +$, $1 = -$  => Range: $-(2^{n-1}-1) \le x \le 2^{n-1}-1$

> Rmk: $10\ldots0$ (0) → $10\ldots01$ (−1) → $10\ldots010$ (−2) → … => structure: `sign | usual dir`

2. Two's complement (used by computers):
	- Positive: "usual" representation
	- Negative: $(x + 2^n)_2$
	Range: $-2^{n-1} \le x \le 2^{n-1}-1$ (only one repr for 0)

> Rmk: $1\ldots11$ (−1) → $1\ldots10$ (−2) → … => "going backward", but makes sense since the order is correct: $10\ldots0 \;(-2^{n-1}) < 1\ldots10 \;(-2) < 1\ldots1 \;(-1)$

Computers usually use $n = k \cdot \text{byte}$ (8 bits), mainly $k = 4$ (32 bits) or $k = 8$ (64 bits), depending on architecture.

## $\mathbb{R}$

==Floating-point repr== with "==scientific notation==" (but only ==one integer digit==).
Standard IEEE 754: single precision (32 bits) and double precision (64 bits).

**Single precision:**

| 1 bit | 8 bits | 23 bits |
|---|---|---|
| sign $S$ | exponent $E$ | mantissa $M$ |

$= (-1)^S \cdot 1,M \cdot 2^{E-127}$
- $1,M$ = normalized
- $2^{E-127}$ = where to put the comma ( $\cdot$ 2 = shift in binary)

=> $2^{32}$ != numbers (half positive, half negative), but **not uniformly distributed**, more dense near 0: 0 - 0.25 - 0.5 - 1 - 2 - 4 → each interval holds $2^{23}$ values

> Rmk: ==No infinite precision== ⇒ attention to  ==equivalent real expressions==, since the ==equality operators== (ex. `==`) can give `False` if there is an approximation error (truncation or computations).
> Ex: $1,0\ldots1 + 0,0\ldots01 = 1,0\ldots1$ (too 0)