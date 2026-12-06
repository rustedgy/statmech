# Large-`N` Counting: Equal Microstate Weights, Stirling's Approximation, and the Most Numerous Distribution

## Purpose and connection with the finite counting framework

The preceding chapter defined a finite collection of labelled particles, a finite set of allowed values

$$
S_U=\{U_1,U_2,\ldots,U_M\},
$$

and the occupation numbers $n_j$, where $n_j$ counts how many particles carry the value $U_j$. It showed that the number of assignments with a specified occupation list is

$$
W(\boldsymbol n)=\frac{N!}{\prod_{j=1}^{M}n_j!}.
$$

This chapter takes equal weighting of admitted microstates as its starting point. Rather than selecting the occupation list with the largest count at the outset, we first average over **all** microstates satisfying the specified total-value condition. We then group those microstates by occupation numbers and use Stirling's approximation to show why, for large $N$, the average is concentrated near the most numerous distribution.

The assumptions remain purely combinatorial: a fixed number of labelled particles, a finite set of allowed values, a specified total (or tolerance), and equal weight for every admitted assignment. No assumptions about dynamics, interactions, physical mechanisms, or thermodynamic behaviour are made.

## 1. Equal weighting of all microstates in a macrostate

Consider three labelled particles, $P=\{1,2,3\}$, with allowed values

$$
S_U=\{0,1,2,3\},
$$

and require the total to be exactly $3$:

$$
u_1+u_2+u_3=3.
$$

A microstate is an ordered triple $(u_1,u_2,u_3)$. The complete list of admitted microstates is

$$
\begin{aligned}
&(0,1,2),\ (0,2,1),\
&(1,0,2),\ (1,2,0),\
&(2,0,1),\ (2,1,0),\\
&(0,0,3),\ (0,3,0),\ (3,0,0),\\
&(1,1,1).
\end{aligned}
$$

There are ten microstates. The first six have occupation numbers $(n_0,n_1,n_2,n_3)=(1,1,1,0)$; the next three have $(2,0,0,1)$; the last has $(0,3,0,0)$.

We assign equal probability to each of the ten microstates. Thus, each has probability $1/10$. To find the average number of particles carrying each value, count the total occurrences of that value across all ten microstates:

| Value | Total occurrences across the ten microstates | Average occupation |
|---|---:|---:|
| $0$ | $12$ | $12/10$ |
| $1$ | $9$ | $9/10$ |
| $2$ | $6$ | $6/10$ |
| $3$ | $3$ | $3/10$ |

There are three particles in each microstate, so there are thirty particle-value occurrences in total. The probability that a particle chosen uniformly from the three labels and the ten equally weighted microstates carries a particular value is therefore

$$
\boxed{
p_0=\frac{12}{30}=0.4,\quad
p_1=\frac{9}{30}=0.3,\quad
p_2=\frac{6}{30}=0.2,\quad
p_3=\frac{3}{30}=0.1.
}
$$

These probabilities add to one, and their average value is

$$
0p_0+1p_1+2p_2+3p_3=1,
$$

which is the prescribed total divided by the number of particles.

This example also illustrates why all admitted microstates must be included. The microstate $(1,1,1)$ is allowed and contributes three occurrences of the value $1$. Omitting it would give an incorrect average.

The distribution $(1,1,1,0)$ is the most numerous one in this example, because it contains six microstates. But its equal-occupation fractions $(1/3,1/3,1/3,0)$ are not the averages over the entire macrostate. The macrostate average includes the other distributions as well, each weighted by the number of microstates it contains.

For a general macrostate $\mathcal M$, the average occupation number of value $U_j$ is

$$
\boxed{
\mathbb E[n_j\mid\mathcal M]
=
\frac{\displaystyle\sum_{\boldsymbol n\ \mathrm{allowed}}
W(\boldsymbol n)n_j}
{\displaystyle\sum_{\boldsymbol n\ \mathrm{allowed}}
W(\boldsymbol n)}.
}
$$

The corresponding average fraction is $\mathbb E[n_j\mid\mathcal M]/N$. The sums are over all allowed integer occupation lists, and $W(\boldsymbol n)$ counts the microstates in each list.

## 2. Grouping microstates into distributions

### Probability assigned to a distribution

Let $\mathcal M$ be the macrostate defined by the specified total-value condition. Every microstate in $\mathcal M$ is assigned the same probability. Since the number of microstates in the distribution with occupation list $\boldsymbol n$ is

$$
W(\boldsymbol n)=\frac{N!}{\prod_j n_j!},
$$

and the distributions partition the macrostate into disjoint subsets, the total number of admitted microstates is

$$
|\mathcal M|=\sum_{\boldsymbol m\ \mathrm{allowed}}W(\boldsymbol m).
$$

It follows that the probability of an allowed occupation list is

$$
\boxed{
P(\boldsymbol n\mid\mathcal M)
=
\frac{W(\boldsymbol n)}
{\displaystyle\sum_{\boldsymbol m\ \mathrm{allowed}}W(\boldsymbol m)},
\qquad \boldsymbol n\ \mathrm{allowed}.
}
$$

Thus the probability of a distribution is proportional to its multiplicity. The list with the largest $W(\boldsymbol n)$ is the most probable *individual distribution*. But this does not mean that we should discard the other distributions when calculating an average over the macrostate. Every admitted microstate has equal weight; distributions with more microstates simply contain a larger share of the macrostate.

In particular, the average occupation number is obtained by weighting each occupation list by its multiplicity:

$$
\mathbb E[n_j\mid\mathcal M]
=
\sum_{\boldsymbol n\ \mathrm{allowed}}
P(\boldsymbol n\mid\mathcal M)n_j
=
\frac{\displaystyle\sum_{\boldsymbol n\ \mathrm{allowed}}
W(\boldsymbol n)n_j}
{\displaystyle\sum_{\boldsymbol n\ \mathrm{allowed}}
W(\boldsymbol n)}.
$$

This is the general form of the direct microstate average calculated in the finite example in Section 1.

## 3. Fractions of particles and Stirling's approximation

Define the fraction of particles carrying the value $U_j$ by

$$
p_j=\frac{n_j}{N}.
$$

The fractions satisfy

$$
p_j\geq0,\qquad \sum_{j=1}^{M}p_j=1.
$$

If the total is specified exactly, or within a fixed tolerance that does not grow with $N$, the average value per particle is fixed to leading order:

$$
\sum_jp_jU_j\simeq\overline U,
\qquad
\overline U=\frac{U_*}{N}.
$$

The approximation sign allows for the finite tolerance and for the fact that the fractions come from integer counts. We will return to the scaling of the tolerance in Section 8.

The number of assignments for a given list is

$$
W=\frac{N!}{\prod_j(Np_j)!}.
$$

For large positive integers $r$, Stirling's approximation is

$$
\ln(r!)
=
r\ln r-r+\frac{1}{2}\ln(2\pi r)+O(r^{-1}).
$$

At leading order, $\ln(r!)\simeq r\ln r-r$. Applying this to $N!$ and to each $(Np_j)!$ gives

$$
\begin{aligned}
\ln W
&\simeq N\ln N-N
-\sum_j\left[Np_j\ln(Np_j)-Np_j\right]\\
&=N\ln N-N
-N\sum_jp_j\ln N
-N\sum_jp_j\ln p_j
+N\sum_jp_j\\
&=-N\sum_{j=1}^{M}p_j\ln p_j.
\end{aligned}
$$

In the last step we used $\sum_jp_j=1$. Thus, to leading order in $N$,

$$
\boxed{
\ln W\simeq -N\sum_jp_j\ln p_j.
}
$$

Since the logarithm is an increasing function, maximizing $W$ is equivalent to maximizing $\ln W$. The large-$N$ problem is therefore to maximize

$$
-\sum_jp_j\ln p_j
$$

subject to

$$
\sum_jp_j=1,
\qquad
\sum_jp_jU_j=\overline U,
\qquad p_j\geq0.
$$

This is a continuous maximization of the leading approximation, not a change to the exact finite counting problem. The actual occupation numbers are still integers. Once the most likely fractions have been found, the corresponding counts are approximately $Np_j$ and must be rounded or adjusted to satisfy the original integer constraints.

### When is the approximation reliable?

The leading Stirling expression is reliable when the occupations that contribute appreciably satisfy $Np_j\gg1$. If a value has an occupation of order one, Stirling's approximation for that particular factorial is not accurate. Boundary cases with $p_j=0$ are handled by omitting that value from the occupied set, using the convention $0\ln0=0$ in the leading expression.

If all $p_j$ are positive and all $Np_j$ are large, retaining the square-root factors in Stirling's formula gives the more detailed approximation

$$
W\simeq
(2\pi N)^{(1-M)/2}
\left(\prod_jp_j^{-1/2}\right)
\exp\left[-N\sum_jp_j\ln p_j\right].
$$

The exponential factor determines the leading large-$N$ comparison between distributions. The remaining factor gives a smaller correction.

## 4. Finding the most numerous fractions

We maximize

$$
F(\boldsymbol p)=-\sum_jp_j\ln p_j
$$

subject to normalization and the prescribed average. Introduce two multipliers, $a$ and $\lambda$, and form

$$
\mathcal L
=
-\sum_jp_j\ln p_j
-a\left(\sum_jp_j-1\right)
-\lambda\left(\sum_jp_jU_j-\overline U\right).
$$

At an interior maximum, the derivative with respect to each fraction is zero:

$$
\frac{\partial\mathcal L}{\partial p_j}
=-(\ln p_j+1)-a-\lambda U_j=0.
$$

Therefore

$$
\ln p_j=-(1+a)-\lambda U_j,
$$

so that

$$
p_j=Ae^{-\lambda U_j},
$$

where $A$ is independent of $j$. The normalization condition determines $A$. Define the finite positive sum

$$
Q(\lambda)=\sum_{k=1}^{M}e^{-\lambda U_k}.
$$

Then $A=1/Q(\lambda)$, and the most numerous fractions are

$$
\boxed{
p_j^*
=
\frac{e^{-\lambda U_j}}{Q(\lambda)}
=
\frac{e^{-\lambda U_j}}
{\displaystyle\sum_{k=1}^{M}e^{-\lambda U_k}}.
}
$$

The corresponding occupation numbers are

$$
\boxed{n_j^*\simeq Np_j^*.}
$$

The multiplier $\lambda$ is chosen so that the prescribed average is reproduced:

$$
\boxed{
\overline U
=
\sum_jU_jp_j^*
=
\frac{\displaystyle\sum_jU_je^{-\lambda U_j}}
{\displaystyle\sum_je^{-\lambda U_j}}.
}
$$

This equation generally determines $\lambda$ numerically once the allowed values and the desired average are specified. The units of $\lambda$ are the reciprocal of the units of $U$.

### Why this is a maximum

The second derivative of $F$ with respect to the fractions is diagonal:

$$
\frac{\partial^2F}{\partial p_j\partial p_k}
=-\frac{\delta_{jk}}{p_j}.
$$

For positive fractions this quadratic form is strictly negative for every nonzero change in the fractions. Thus $F$ is strictly concave. The constraints are linear, so any interior stationary point is the unique maximum among the allowed fractions. If the prescribed average is at an endpoint of the allowed range, the maximum instead lies on the boundary: all particles carry the smallest or the largest allowed value.

## 5. Averaging over the macrostate and concentration near the maximum

### Exact average probability for one particle label

The exact probability statement concerns the entire macrostate, not just its most numerous distribution. Choose one of the $N$ labels. Since every admitted microstate is equally weighted and the labels are symmetric, the probability that this particle carries $U_j$ is

$$
\boxed{
\Pr(u_i=U_j\mid\mathcal M)
=
\frac{\mathbb E[n_j\mid\mathcal M]}{N}.
}
$$

This is an exact finite-$N$ relation for any particular label $i$. By the concentration result below, it approaches $p_j^*$ for large $N$ when feasible integer occupation lists approach the continuous maximum.

The probability is the same for every particle label. The particles are distinguishable for counting assignments, but no label is preferred by the constraints.

This is distinct from the probability of one particular complete assignment, which is $1/|\mathcal M(U_*,\epsilon)|$. The quantity $p_j^*$ approximates the average probability for the value carried by a selected particle when the large-$N$ concentration conditions hold.

### Why the macrostate average approaches the most numerous fractions

The statement that the average fractions approach the most numerous fractions is a consequence of a concentration argument. We now give the argument in detail. It has two ingredients: the multiplicity of a distribution decreases exponentially with its distance from the maximizing fractions, while the number of different occupation lists grows only polynomially with $N$.

We first treat an exact average-value constraint. Assume that the allowed values $U_j$ and their number $M$ are fixed as $N$ grows, and that the prescribed average is an interior feasible value. In particular, assume that the maximizing fractions $p_j^*$ found in Section 4 are all positive. We also need a feasibility condition: for each sufficiently large $N$, there must be at least one allowed integer occupation list whose fractions approach $\boldsymbol p^*$ as $N$ grows. This condition is not automatic for arbitrary real values $U_j$ and an exact integer total; its role will be made explicit below.

#### 1. The exact exponential penalty for a different fraction list

For any normalized fraction list $\boldsymbol p$, define

$$
H(\boldsymbol p)=-\sum_jp_j\ln p_j,
$$

with $0\ln0=0$. Stirling's approximation gives, when the occupied counts are large,

$$
\ln W(\boldsymbol p)=NH(\boldsymbol p)+O(\ln N).
$$

The maximizing fractions satisfy

$$
\ln p_j^*=-\lambda U_j-\ln Q(\lambda).
$$

Consider another fraction list $\boldsymbol p$ satisfying the same normalization and the same average-value constraint as $\boldsymbol p^*$. Define

$$
D(\boldsymbol p\Vert\boldsymbol p^*)
=\sum_jp_j\ln\frac{p_j}{p_j^*}.
$$

Using the two constraints,

$$
\begin{aligned}
\sum_jp_j\ln p_j^*
&=-\lambda\sum_jp_jU_j-\ln Q(\lambda)\sum_jp_j\\
&=-\lambda\overline U-\ln Q(\lambda)\\
&=\sum_jp_j^*\ln p_j^*.
\end{aligned}
$$

Consequently,

$$
\begin{aligned}
H(\boldsymbol p)-H(\boldsymbol p^*)
&=-\sum_jp_j\ln p_j+\sum_jp_j^*\ln p_j^*\\
&=-\sum_jp_j\ln\frac{p_j}{p_j^*}\\
&=-D(\boldsymbol p\Vert\boldsymbol p^*).
\end{aligned}
$$

Thus the leading logarithmic multiplicity difference is

$$
\boxed{
\ln W(\boldsymbol p)-\ln W(\boldsymbol p^*)
\simeq -N D(\boldsymbol p\Vert\boldsymbol p^*).
}
$$

The non-negativity of $D$ follows, for example, from $\ln x\leq x-1$: applying this with $x=p_j^*/p_j$ for positive $p_j$ gives

$$
-D
=\sum_{j:p_j>0}p_j\ln\frac{p_j^*}{p_j}
\leq
\sum_{j:p_j>0}(p_j^*-p_j)
\leq 0.
$$

Equality requires $\boldsymbol p=\boldsymbol p^*$. Hence every different feasible fraction list has a smaller leading multiplicity.


The local expansion above suggests a useful way to construct alternatives to the maximizing distribution. Instead of changing just a few probabilities, we can make a small change to each of a large number of probabilities while preserving both constraints.

Write

$$
p_j=p_j^*+h_j.
$$

The changes must obey

$$
\sum_{j} h_j=0,
\qquad
\sum_{j} U_j h_j=0.
$$

For sufficiently small changes, all probabilities remain non-negative. The relative entropy then has the quadratic form

$$
D(\boldsymbol p\Vert\boldsymbol p^*)
=
\frac{1}{2}\sum_{j}\frac{h_j^2}{p_j^*}
+
O\!\left(\sum_{j}\frac{\lvert h_j\rvert^3}{(p_j^*)^2}\right).
$$

Thus the penalty is controlled by the *sum* of the weighted squared changes, not by the change in any one probability. If this sum remains positive, however small the individual changes are, multiplying $D$ by a sufficiently large $N$ gives a large reduction in multiplicity.

### Numerical illustration with one thousand probabilities

Take $M=1000$ allowed values

$$
U_j=j,\qquad j=0,1,\ldots,999.
$$

Choose the target average to be the midpoint,

$$
\overline U=499.5.
$$

The maximizing distribution is uniform:

$$
p_j^*=\frac{1}{1000}.
$$

We now perturb every probability by the same relative amount in magnitude. Let $\epsilon$ be small and define

$$
p_j=p_j^*+h_j,
\qquad
h_j=\epsilon p_j^*s_j,
$$

where $s_j=+1$ for $j=0,\ldots,249$ and $j=750,\ldots,999$, and $s_j=-1$ for $j=250,\ldots,749$. Thus exactly 500 probabilities increase by the fraction $\epsilon$ of their original value, and exactly 500 decrease by that fraction. In particular,

$$
|h_j|=\epsilon p_j^*
$$

for every $j$.

The two constraints are preserved. There are equal numbers of positive and negative signs, so $\sum_js_j=0$ and hence $\sum_jh_j=0$. Also, the sign pattern is symmetric about $j=499.5$, so

$$
\sum_jU_jh_j
=\frac{\epsilon}{1000}\sum_jj s_j
=0.
$$

Consequently, the perturbed probabilities are normalized and have the same average value, $499.5$, as the maximizing distribution. They are all positive provided $0<\epsilon<1$.

For this choice, the relative entropy is particularly simple. Since half the signs are positive and half are negative,

$$
\begin{aligned}
D(\boldsymbol p\Vert\boldsymbol p^*)
&=\sum_{j=0}^{999}p_j\ln\frac{p_j}{p_j^*}\\
&=\frac12\left[
(1+\epsilon)\ln(1+\epsilon)
+(1-\epsilon)\ln(1-\epsilon)
\right].
\end{aligned}
$$

Expanding the logarithms for small $\epsilon$ gives

$$
D
=\frac{\epsilon^2}{2}
+\frac{\epsilon^4}{12}
+\frac{\epsilon^6}{30}
+O(\epsilon^8)
\simeq\frac{\epsilon^2}{2}.
$$

Now take

$$
\epsilon=\frac{1}{1,000,000}=10^{-6}.
$$

Then

$$
D\simeq5.00000000000083\times10^{-13}.
$$

The leading logarithmic multiplicity difference is

$$
\ln W(\boldsymbol p)-\ln W(\boldsymbol p^*)
\simeq-ND.
$$

To make the ratio of multiplicities about $e^{-10}$, choose $N$ so that $ND\simeq10$:

$$
N\simeq\frac{10}{D}
\simeq2.0\times10^{13}.
$$

For this value of $N$, the leading estimate is

$$
\frac{W(\boldsymbol p)}{W(\boldsymbol p^*)}
\simeq e^{-10}
\simeq4.54\times10^{-5}.
$$

Thus the perturbed distribution has only about 0.0045 per cent of the multiplicity of the uniform distribution, even though **each probability differs from its maximizing value by only one part in a million**.

The integer occupation numbers can be chosen exactly for this illustration. With $N=2\times10^{13}$, each unperturbed occupation is $Np_j^*=2\times10^{10}$. The perturbation changes each occupation by $\epsilon Np_j^*=20,000$: add 20,000 to the first and last 250 occupations, and subtract 20,000 from the middle 500. These are integers, all occupations remain positive, and the two constraints are satisfied exactly. In particular, the total value remains $N\times499.5$ because the changes are symmetric about the midpoint.

The estimate compares the leading exponential parts of the two multinomial multiplicities, as obtained from Stirling's approximation. Here all occupations are very large, so the approximation is well within its intended regime. The example shows why a tiny relative change in each of a thousand probabilities can nevertheless produce a substantial multiplicity difference when $N$ is sufficiently large.

#### 2. A fixed distance from the maximum gives a fixed positive penalty

Let distance be measured, for definiteness, by the Euclidean norm. Fix any $\delta>0$ and consider the feasible fraction lists satisfying

$$
\lVert\boldsymbol p-\boldsymbol p^*\rVert\geq\delta.
$$

The set of normalized non-negative fractions satisfying the exact average constraint is closed and bounded, hence compact. The subset at distance at least $\delta$ is compact as well. The function $D(\boldsymbol p\Vert\boldsymbol p^*)$ is continuous on this set and is zero only at $\boldsymbol p^*$. Since that point is excluded, there is a positive number $c_\delta$ such that

$$
D(\boldsymbol p\Vert\boldsymbol p^*)\geq c_\delta>0
$$

for every feasible list in this subset.

This is stronger than saying that each individual list away from the maximum has a smaller count. It says that a fixed-size departure from the maximum has a penalty bounded away from zero, independent of $N$. Its multiplicity is therefore smaller by an exponential factor of order $e^{-Nc_\delta}$, up to the subleading factors in Stirling's approximation.

#### 3. The number of lists cannot overcome the exponential penalty

Each occupation number is an integer between $0$ and $N$. There are at most

$$
(N+1)^M
$$

possible occupation lists. This is a polynomial in $N$ because $M$ is fixed.

By the feasibility condition stated above, choose an allowed sequence $\boldsymbol p^{(N)}$ with $\boldsymbol p^{(N)}\to\boldsymbol p^*$. Since all components of $\boldsymbol p^*$ are positive, Stirling's approximation applies to this sequence for sufficiently large $N$, and

$$
\frac{1}{N}\ln W(\boldsymbol p^{(N)})
\longrightarrow H(\boldsymbol p^*).
$$

On the other hand, for lists at distance at least $\delta$, the entropy gap just established gives a leading exponent no larger than $H(\boldsymbol p^*)-c_\delta$. The exact multinomial bound

$$
W(\boldsymbol n)\leq
\exp\!\left[NH(\boldsymbol p)\right]
$$

also holds, including when some occupations vanish. To see this, put $p_j=n_j/N$ in the multinomial expansion of $1=(\sum_jp_j)^N$; its term corresponding to $\boldsymbol n$ is $W(\boldsymbol n)\prod_jp_j^{n_j}\leq1$.

The probability of being at distance at least $\delta$ is therefore bounded by

$$
\begin{aligned}
&\Pr\!\left(
\lVert\boldsymbol n/N-\boldsymbol p^*\rVert\geq\delta
\mid\mathcal M
\right)\\
&\quad\leq
\frac{(N+1)^M
\exp\{N[H(\boldsymbol p^*)-c_\delta]\}}
{W(\boldsymbol n^{(N)})}.
\end{aligned}
$$

Because $N^{-1}\ln W(\boldsymbol n^{(N)})\to H(\boldsymbol p^*)$, the right-hand side tends to zero exponentially fast, apart from factors growing polynomially with $N$. More explicitly, for sufficiently large $N$ the denominator is at least $\exp\{N[H(\boldsymbol p^*)-c_\delta/2]\}$, so the bound is at most

$$
(N+1)^M e^{-Nc_\delta/2}\longrightarrow0.
$$

We have thus proved concentration in the following precise sense: for every fixed $\delta>0$, the total conditional probability of all allowed fraction lists farther than $\delta$ from $\boldsymbol p^*$ tends to zero.

#### 4. Concentration implies convergence of the macrostate average

Write $\boldsymbol P_N=\boldsymbol n/N$ for the random fraction list obtained by choosing a microstate uniformly from the macrostate and recording its occupation fractions. Each component of $\boldsymbol P_N$ lies between zero and one. For any component $j$ and any $\delta>0$,

$$
\begin{aligned}
\left|\mathbb E[P_{N,j}\mid\mathcal M]-p_j^*\right|
&\leq
\mathbb E[|P_{N,j}-p_j^*|\mid\mathcal M]\\
&\leq
\delta+
\Pr\!\left(
\lVert\boldsymbol P_N-\boldsymbol p^*\rVert\geq\delta
\mid\mathcal M
\right).
\end{aligned}
$$

The second term tends to zero by the concentration result. Taking the limit superior gives a bound of $\delta$; since $\delta$ can be chosen arbitrarily small,

$$
\boxed{
\lim_{N\to\infty}
\mathbb E\!\left[\frac{n_j}{N}\,\middle|\,\mathcal M\right]
=p_j^*.
}
$$

This is the required conclusion. It is a statement about the average over **all** microstates in the macrostate. The other occupation lists have not been discarded; their combined probability becomes negligible when they remain a fixed distance from the maximizing fractions.

#### 5. Local form of the concentration near the maximum

The same result can be seen locally by expanding $H$ about $\boldsymbol p^*$. Write

$$
p_j=p_j^*+h_j.
$$

For a change that preserves the two constraints,

$$
\sum_jh_j=0,
\qquad
\sum_jU_jh_j=0.
$$

The first derivative of $H$ is $-(\ln p_j+1)$. At $\boldsymbol p^*$, the linear change is

$$
\begin{aligned}
\sum_j[-(\ln p_j^*+1)]h_j
&=\sum_j(\lambda U_j+\ln Q-1)h_j\\
&=0,
\end{aligned}
$$

where both constraints on $\boldsymbol h$ have been used. The second derivative is diagonal, with entries $-1/p_j$. Taylor expansion therefore gives

$$
H(\boldsymbol p^*+\boldsymbol h)
=
H(\boldsymbol p^*)
-\frac12\sum_j\frac{h_j^2}{p_j^*}
+O(\lVert\boldsymbol h\rVert^3).
$$

The quadratic term is strictly negative for every nonzero allowed change $\boldsymbol h$. In the multiplicity, this becomes

$$
\ln W(\boldsymbol p^*+\boldsymbol h)
-
\ln W(\boldsymbol p^*)
\simeq
-\frac{N}{2}\sum_j\frac{h_j^2}{p_j^*}.
$$

Thus a departure of size $\lVert\boldsymbol h\rVert$ incurs a logarithmic multiplicity penalty of order $N\lVert\boldsymbol h\rVert^2$. The appreciable contributions come from deviations of order $N^{-1/2}$; deviations much larger than this are increasingly suppressed. This local quadratic description is the more detailed version of the fixed-distance concentration argument above. It presumes an interior maximum and non-degenerate constraint directions.

#### 6. What the feasibility condition does, and does not, assume

The proof requires allowed integer occupation lists to approach the continuous maximizing fractions. For an exact total and arbitrary real allowed values, this need not hold automatically: integer equations can impose arithmetic restrictions, and a proposed total may have no solutions for some values of $N$. If no such feasible sequence exists, the continuous maximizer alone does not determine the exact discrete macrostate average. One must instead maximize over the actually admitted integer lists.

For a fixed tolerance $\epsilon$ on the total, write $\mu=\sum_jp_jU_j$ for the average of an admitted list and $\overline U$ for the target average. The relative-entropy identity becomes

$$
H(\boldsymbol p)-H(\boldsymbol p^*)
=-D(\boldsymbol p\Vert\boldsymbol p^*)-\lambda(\mu-\overline U).
$$

Since $|\mu-\overline U|\leq\epsilon/N$, the additional contribution to the logarithmic multiplicity is bounded in magnitude by $|\lambda|\epsilon$. If the target averages remain in the interior so that $\lambda$ stays bounded, this is of order one and does not change the order-$N$ concentration argument. Feasible integer lists must still approach the relevant continuous maximizing fractions. The separate discussion in Section 8 explains how the conclusion changes when the tolerance grows in proportion to $N$.

The result is therefore a mathematical consequence of multinomial counting, Stirling's approximation, strict concavity, and the stated feasibility condition. It does not require any dynamical or physical assumption.

## 6. Average values and their fluctuations in the large-`N` description

For any function $f(U)$ defined on the allowed values, its average under the fractions $p_j^*$ is

$$
\boxed{
\langle f(U)\rangle
=
\sum_jf(U_j)p_j^*
=
\frac{\displaystyle\sum_jf(U_j)e^{-\lambda U_j}}
{Q(\lambda)}.
}
$$

In particular, the average value is

$$
\boxed{
\langle U\rangle
=
\frac{\sum_jU_je^{-\lambda U_j}}
{\sum_je^{-\lambda U_j}}
=
\overline U.
}
$$

The average of the square is

$$
\langle U^2\rangle
=
\frac{\sum_jU_j^2e^{-\lambda U_j}}
{\sum_je^{-\lambda U_j}}.
$$

The spread of the allowed values under these probabilities is measured by

$$
\boxed{
\sigma_U^2
=
\langle U^2\rangle-\langle U\rangle^2.
}
$$

The same results can be obtained by differentiating $Q(\lambda)$. The reason is that differentiating an exponential $e^{-\lambda U_j}$ brings down a factor of $-U_j$. The normalization by $Q$ then turns the resulting sums into averages with the probabilities $p_j^*$.

Since
$$
\frac{dQ}{d\lambda}
=-\sum_jU_je^{-\lambda U_j},
$$
and
$$
\langle U\rangle
=\sum_jU_jp_j^*
=\frac{\sum_jU_je^{-\lambda U_j}}{Q},
$$
we obtain
$$
\frac{d}{d\lambda}\ln Q
=\frac{1}{Q}\frac{dQ}{d\lambda}
=-\langle U\rangle.
$$
Thus
$$
\boxed{
\langle U\rangle
=-\frac{d}{d\lambda}\ln Q(\lambda).
}
$$

**Second derivative: the variance.** To differentiate the mean explicitly, write
$$
A_1(\lambda)=\sum_jU_je^{-\lambda U_j},
\qquad
\langle U\rangle=\frac{A_1}{Q}.
$$
Differentiating the numerator gives
$$
A_1'=-\sum_jU_j^2e^{-\lambda U_j},
\qquad
Q'=-A_1.
$$
Using the quotient rule,
$$
\begin{aligned}
\frac{d\langle U\rangle}{d\lambda}
&=\frac{A_1'Q-A_1Q'}{Q^2}\\
&=-\frac{\sum_jU_j^2e^{-\lambda U_j}}{Q}
+\left(\frac{\sum_jU_je^{-\lambda U_j}}{Q}\right)^2\\
&=-\langle U^2\rangle+\langle U\rangle^2.
\end{aligned}
$$
Because the first derivative of $\ln Q$ is $-\langle U\rangle$, differentiating it once more changes the sign:
$$
\boxed{
\frac{d^2}{d\lambda^2}\ln Q(\lambda)
=\langle U^2\rangle-\langle U\rangle^2
=\sigma_U^2.
}
$$
This is the variance, since expanding the square in its definition gives
$$
\begin{aligned}
\left\langle(U-\langle U\rangle)^2\right\rangle
&=\langle U^2\rangle
-2\langle U\rangle\langle U\rangle
+\langle U\rangle^2\\
&=\langle U^2\rangle-\langle U\rangle^2.
\end{aligned}
$$
It follows in particular that
$$
\boxed{
\frac{d\langle U\rangle}{d\lambda}
=-\sigma_U^2\leq0.
}
$$
If at least two distinct values have nonzero probabilities, the variance is positive and the inequality is strict. Thus the average value decreases continuously as $\lambda$ increases. For an average strictly between the smallest and largest allowed values, this also establishes that there is exactly one finite value of $\lambda$ that produces the required average.

**Third derivative: the negative third central moment.** It is important to distinguish the *raw third moment* $\langle U^3\rangle$ from the *third central moment* $\langle(U-\langle U\rangle)^3\rangle$. The third derivative of $\ln Q$ is not the raw third moment.

The same quotient-rule calculation used above, now applied to the second moment, gives
$$
\frac{d\langle U^2\rangle}{d\lambda}
=-\langle U^3\rangle
+\langle U^2\rangle\langle U\rangle.
$$
We also already have
$$
\frac{d\langle U\rangle}{d\lambda}
=-\langle U^2\rangle+\langle U\rangle^2.
$$
Differentiate the variance expression and substitute these two results:
$$
\begin{aligned}
\frac{d^3}{d\lambda^3}\ln Q
&=\frac{d}{d\lambda}
\left(\langle U^2\rangle-\langle U\rangle^2\right)\\
&=-\langle U^3\rangle
+\langle U^2\rangle\langle U\rangle
-2\langle U\rangle\cdot
\frac{d\langle U\rangle}{d\lambda}\\
&=-\langle U^3\rangle
+3\langle U\rangle\langle U^2\rangle
-2\langle U\rangle^3.
\end{aligned}
$$
On the other hand, expanding the third central moment gives
$$
\begin{aligned}
\left\langle(U-\langle U\rangle)^3\right\rangle
&=\langle U^3\rangle
-3\langle U\rangle\langle U^2\rangle
+3\langle U\rangle^2\langle U\rangle
-\langle U\rangle^3\\
&=\langle U^3\rangle
-3\langle U\rangle\langle U^2\rangle
+2\langle U\rangle^3.
\end{aligned}
$$
Comparing the last two expressions,
$$
\boxed{
\frac{d^3}{d\lambda^3}\ln Q(\lambda)
=-\left\langle
(U-\langle U\rangle)^3
\right\rangle.
}
$$
The minus sign ultimately comes from the factor $e^{-\lambda U_j}$: each differentiation brings down one factor of $-U_j$. The third central moment measures the asymmetry of the distribution about its mean; it is distinct from the raw third moment.

These derivative identities are useful because they generate averages and measures of spread and asymmetry directly from the normalizing sum, without having to evaluate each weighted sum from scratch.

### A point about fluctuations of the total

The variance $\sigma_U^2$ above describes the spread of the value carried by one particle under the probabilities $p_j^*$. If $N$ values were selected independently using these probabilities, the variance of their sum would be $N\sigma_U^2$. That independent-selection statement is a useful way to interpret the fractions, but it is not an exact description of assignments after conditioning on a fixed total. In the exact-total case, the sum is fixed and has no fluctuation at all. The occupation numbers are also linked by both constraints, so their fluctuations cannot be treated as independent.

## 7. Worked example: three allowed values

Let

$$
S_U=\{0,1,2\}
$$

and prescribe the average value

$$
\overline U=0.8.
$$

The large-$N$ fractions are

$$
p_0^*=\frac{1}{Q},\qquad
p_1^*=\frac{e^{-\lambda}}{Q},\qquad
p_2^*=\frac{e^{-2\lambda}}{Q},
$$

where

$$
Q=1+e^{-\lambda}+e^{-2\lambda}.
$$

Put $q=e^{-\lambda}$. The average-value condition becomes

$$
\frac{q+2q^2}{1+q+q^2}=0.8.
$$

Rearranging,

$$
6q^2+q-4=0.
$$

The positive solution is

$$
q=\frac{-1+\sqrt{97}}{12}\simeq0.7374,
$$

so

$$
\lambda=-\ln q\simeq0.3046.
$$

The resulting fractions are

$$
\boxed{
p_0^*\simeq0.4384,\qquad
p_1^*\simeq0.3233,\qquad
p_2^*\simeq0.2384.
}
$$

They add to one, and their average is

$$
0p_0^*+1p_1^*+2p_2^*=0.8.
$$

For $N=10^6$ and exact total $U_{\mathrm{tot}}=800000$, one nearby integer occupation list is

$$
n_0=438371,\qquad
n_1=323258,\qquad
n_2=238371.
$$

These counts add to $10^6$ and give $n_1+2n_2=800000$. They are very close to $Np_j^*$. In this example they are also the exact integer maximizer. To check this directly, write $t=n_2$, so that $n_1=800000-2t$ and $n_0=200000+t$. The ratio of consecutive counts is $W(t+1)/W(t)=n_1(n_1-1)/[(n_0+1)(t+1)]$.

This ratio decreases as $t$ increases. It is approximately $1.0000169$ at $t=238370$ and $0.9999981$ at $t=238371$. Thus the count increases up to $t=238371$ and decreases after it, proving that the displayed list is the exact integer maximizer for this example.

The example also shows that the probabilities need not be equal. The lower allowed values occur in larger fractions when the required average is below the simple arithmetic mean of the three allowed values.

## 8. The role of the tolerance for large $N$

The preceding chapter used a tolerance on the total:

$$
\left|\sum_jn_jU_j-U_*\right|\leq\epsilon.
$$

For large $N$, it is important to say how this tolerance behaves as $N$ changes. There are two distinct possibilities.

### 8.1 Fixed total tolerance

If $\epsilon$ is fixed while $N$ grows, the permitted average lies in the interval

$$
\frac{U_*}{N}-\frac{\epsilon}{N}
\leq
\sum_jp_jU_j
\leq
\frac{U_*}{N}+\frac{\epsilon}{N}.
$$

The width of this interval is $2\epsilon/N$, which tends to zero. Provided $U_*/N$ tends to a value $\overline U$, the leading large-$N$ maximization therefore uses the equality constraint

$$
\sum_jp_jU_j=\overline U.
$$

This is the case treated in Sections 3–7.

### 8.2 Tolerance proportional to the number of particles

A different problem is obtained if the total tolerance grows as $\epsilon=N\delta$, where $\delta$ is fixed. Then the allowed average lies in a non-vanishing interval:

$$
\overline U-\delta
\leq
\sum_jp_jU_j
\leq
\overline U+\delta.
$$

The allowed interval must intersect the finite set of attainable averages for the specified $N$ and allowed values; otherwise the macrostate is empty. The interval must in particular overlap the full feasible range from $U_{\min}=\min_jU_j$ to $U_{\max}=\max_jU_j$, but that continuous-range overlap alone does not guarantee that an admitted microstate exists. The large-$N$ maximization is then performed over all fractions whose average lies in the allowed part of this interval. If the unconstrained maximum, $p_j=1/M$, already has an average inside the interval, it is the maximum and $\lambda=0$. Otherwise the maximizing average lies at the boundary of the permitted interval nearest to the unconstrained average, and the formula from Section 4 applies with that boundary average. This follows because the maximum value of $-\sum_jp_j\ln p_j$ at a fixed average is a concave function of that average, with its largest value at the uniform fractions.

There is one endpoint qualification. If the selected boundary average is exactly $U_{\min}$ or $U_{\max}$, the maximizing fractions are concentrated entirely on the corresponding extreme value. This is the limiting case $\lambda\to+\infty$ or $\lambda\to-\infty$, respectively; there is no finite multiplier at either endpoint.

Thus, the exponential form in Section 4 applies to an active average-value constraint. The scale of the tolerance determines whether that constraint is active and, if so, which average value must be used.

## 9. Summary

1. The starting assumption is that every microstate satisfying the specified total-value condition is assigned equal weight. No physical or dynamical assumptions are needed.
2. The average occupation numbers are obtained by counting occurrences across **all** admitted microstates, or equivalently by weighting each allowed occupation list by its multinomial count.
3. The probability of an occupation list is proportional to its number of microstates, $W=N!/\prod_jn_j!$. The most numerous distribution is the most probable individual occupation list, but finite-system averages include all allowed lists.
4. For large $N$, Stirling's approximation gives $\ln W\simeq-N\sum_jp_j\ln p_j$.
5. Maximizing this leading expression at fixed particle number and fixed average value gives
   $$
   p_j^*=\frac{e^{-\lambda U_j}}{\sum_ke^{-\lambda U_k}},
   $$
   where $\lambda$ is fixed by the required average.
6. The relative count of a fraction list away from the maximum is exponentially suppressed in $N$. Provided feasible integer lists approach the continuous maximum, the macrostate average fractions approach $p_j^*$.
7. The normalizing sum $Q(\lambda)$ generates averages:
   $$
   \langle U\rangle=-\frac{d}{d\lambda}\ln Q,
   \qquad
   \sigma_U^2=\frac{d^2}{d\lambda^2}\ln Q.
   $$
8. A fixed tolerance on the total becomes an exact average constraint to leading order. A tolerance proportional to $N$ instead leaves a finite interval of allowed averages and must be treated as a constrained inequality.
9. The large-$N$ result is an approximation to the discrete finite problem. Integer occupation numbers and exact feasibility remain part of the underlying counting framework.
