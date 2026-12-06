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

We first make the probability convention explicit.

Suppose every complete assignment of values to the $N$ labelled particles is counted with equal probability before imposing a restriction on the total. There are $M^N$ such assignments, so each has probability $M^{-N}$.

For a specified occupation list $\boldsymbol n$, there are $W(\boldsymbol n)$ assignments. Therefore its probability before imposing a total-value condition is

$$
\boxed{
P(\boldsymbol n)=\frac{W(\boldsymbol n)}{M^N}
=\frac{N!}{M^N\prod_j n_j!}.
}
$$

Now impose the condition that the total lies within the tolerance specified in the preceding chapter. Let $\mathcal C$ denote the set of allowed occupation lists:

$$
\mathcal C=
\left\{
\boldsymbol n:
\sum_jn_j=N,\quad
\left|\sum_jn_jU_j-U_*\right|\leq\epsilon
\right\}.
$$

Once we restrict attention to assignments satisfying this condition, every admitted assignment is still counted equally. The conditional probability of an allowed occupation list is consequently

$$
\boxed{
P(\boldsymbol n\mid\mathcal C)
=
\frac{W(\boldsymbol n)}
{\displaystyle\sum_{\boldsymbol m\in\mathcal C}W(\boldsymbol m)},
\qquad \boldsymbol n\in\mathcal C.
}
$$

The denominator is the total number of admitted assignments. Thus the probability of an occupation list is proportional to its multiplicity. The list with the largest $W(\boldsymbol n)$ is the most probable *individual distribution*, but this does not mean that we should discard the other distributions when calculating an average over the macrostate.

Every admitted microstate has the same conditional probability. A distribution containing more microstates has a larger probability because more assignments belong to it. A macrostate average, however, includes every allowed distribution, weighted by its multiplicity.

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
r\ln r-r+\frac12\ln(2\pi r)+O(r^{-1}).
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

The result $p_j^*$ has a direct probability interpretation.

Choose one of the $N$ labelled particles at random from an assignment whose occupation list is close to the most numerous list. The fraction of particles carrying $U_j$ is $n_j/N$, which for a most numerous large-$N$ distribution is approximately $p_j^*$. Thus

$$
\boxed{
\Pr(\text{a randomly selected particle carries }U_j)
\simeq p_j^*.
}
$$

There is also an exact finite-$N$ statement when probabilities are taken over all admitted assignments. Let $\mathbb E[n_j\mid\mathcal C]$ be the average occupation number over that set of assignments. Because the particle labels are treated symmetrically,

$$
\Pr(u_i=U_j\mid\mathcal C)
=
\frac{\mathbb E[n_j\mid\mathcal C]}{N}
$$

for any particular label $i$. When the allowed occupation lists are sharply concentrated around the large-$N$ maximizing fractions, this becomes

$$
\Pr(u_i=U_j\mid\mathcal C)\simeq p_j^*.
$$

The probability is the same for every particle label. The particles are distinguishable for counting assignments, but no label is preferred by the constraints.

It is important not to confuse this statement with the probability of one particular complete assignment. Every admitted complete assignment has probability $1/|\mathcal M(U_*,\epsilon)|$. The value $p_j^*$ is instead the approximate probability for the value carried by one selected particle, after all admitted assignments have been considered.

### Why the macrostate average approaches the most numerous fractions

For any allowed occupation list, the exact conditional probability is

$$
P(\boldsymbol n\mid\mathcal C)
=
\frac{W(\boldsymbol n)}
{\displaystyle\sum_{\boldsymbol m\in\mathcal C}W(\boldsymbol m)}.
$$

For large $N$, Stirling's approximation shows that lists with fractions near $\boldsymbol p^*$ have much larger counts than lists whose fractions differ substantially from $\boldsymbol p^*$. We can make this comparison more explicit.

For the moment impose the average-value constraint exactly. Define

$$
D(\boldsymbol p\Vert\boldsymbol p^*)
=
\sum_jp_j\ln\left(\frac{p_j}{p_j^*}\right),
$$

with terms having $p_j=0$ understood to be zero. Since

$$
\ln p_j^*=-\lambda U_j-\ln Q(\lambda),
$$

any other allowed fraction list with the same normalization and average obeys

$$
\sum_jp_j\ln p_j^*
=
-\lambda\overline U-\ln Q(\lambda)
=
\sum_jp_j^*\ln p_j^*.
$$

It follows that

$$
\sum_jp_j\ln p_j
-
\sum_jp_j^*\ln p_j^*
=
D(\boldsymbol p\Vert\boldsymbol p^*).
$$

Comparing the leading logarithmic count at $\boldsymbol p$ with its value at the continuous maximum $\boldsymbol p^*$ gives

$$
\boxed{
-N\sum_jp_j\ln p_j
+N\sum_jp_j^*\ln p_j^*
=
-ND(\boldsymbol p\Vert\boldsymbol p^*).
}
$$

The quantity $D$ is non-negative and is zero only when the two fraction lists are identical. One way to establish non-negativity is to use $\ln x\leq x-1$ for positive $x$. Therefore, any fixed departure from the maximizing fractions reduces the count by an exponential factor as $N$ grows.

The number of possible occupation lists grows only as a power of $N$ when $M$ is fixed: it is at most $(N+1)^M$. This is much slower than an exponential in $N$. Consequently, when feasible integer occupation lists exist whose fractions approach $\boldsymbol p^*$ as $N$ grows, the conditional probability is concentrated in a narrow region around the maximizing fractions. In that case the fractions $p_j^*$ describe the occupation of a typical assignment selected from the admitted set, not merely a formal maximum.

This feasibility qualification matters. The continuous fractions $p_j^*$ need not be approached by integer lists satisfying an exact total for every choice of real allowed values. Nor does a fixed total tolerance guarantee this automatically: arithmetic restrictions can leave only a restricted set of occupation lists, or even make the admitted set empty. The large-$N$ formula describes the exact discrete problem when the allowed integer lists sufficiently sample the continuous constraint surface. If they do not, the discrete maximization from the preceding chapter remains decisive.

For a fixed total tolerance $\epsilon$, write the target average at a given $N$ as $\overline U_N=U_*/N$. An admitted occupation list has an average $\mu=\sum_jp_jU_j$ satisfying $|\mu-\overline U_N|\leq\epsilon/N$. If $\lambda_N$ is the finite multiplier associated with the target average $\overline U_N$, the relative-count identity acquires the additional term $N\lambda_N(\mu-\overline U_N)$:

$$
\ln W(\boldsymbol p)-\ln W(\boldsymbol p_N^*)
\simeq
-ND(\boldsymbol p\Vert\boldsymbol p_N^*)
+N\lambda_N(\mu-\overline U_N).
$$

Here $\boldsymbol p_N^*$ is the continuous maximizing fraction list at average $\overline U_N$. The magnitude of the additional term is at most $|\lambda_N|\epsilon$, which is of order one when the target averages remain in the interior of the feasible range and $\lambda_N$ stays bounded. It therefore does not change the leading, order-$N$ comparison of logarithmic counts. This explains why a fixed total tolerance has the same leading large-$N$ concentration result as an exact average constraint, provided the admitted integer lists are feasible and sufficiently sample the relevant continuous fractions. If the tolerance itself grows in proportion to $N$, the constraint must instead be treated as an interval of allowed averages, as discussed in Section 8.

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

The interval must first overlap the feasible average range from $U_{\min}=\min_jU_j$ to $U_{\max}=\max_jU_j$; otherwise the macrostate is empty. The large-$N$ maximization is then performed over all fractions whose average lies in the allowed part of this interval. If the unconstrained maximum, $p_j=1/M$, already has an average inside the interval, it is the maximum and $\lambda=0$. Otherwise the maximizing average lies at the boundary of the permitted interval nearest to the unconstrained average, and the formula from Section 3 applies with that boundary average. This follows because the maximum value of $-\sum_jp_j\ln p_j$ at a fixed average is a concave function of that average, with its largest value at the uniform fractions.

There is one endpoint qualification. If the selected boundary average is exactly $U_{\min}$ or $U_{\max}$, the maximizing fractions are concentrated entirely on the corresponding extreme value. This is the limiting case $\lambda\to+\infty$ or $\lambda\to-\infty$, respectively; there is no finite multiplier at either endpoint.

Thus, the exponential form in Section 3 applies to an active average-value constraint. The scale of the tolerance determines whether that constraint is active and, if so, which average value must be used.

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
