# Particles in a Vessel: Spatial Distributions and Fluctuations

## Purpose and scope

A gas in a vessel appears, on an ordinary scale, to occupy the vessel fairly uniformly. The molecules are not arranged on a regular grid, however, and at any instant their positions are irregular. Why, then, is it extraordinarily unlikely that all the molecules will be found in one corner, or that a large region of the vessel will contain no molecules at all?

We can investigate this question by counting arrangements. The vessel is divided into cells, and we ask how many arrangements correspond to different numbers of particles in those cells. Two complementary descriptions will be developed:

1. Treat the particles as objects placed in cells. We can distinguish the particles, or regard them as indistinguishable.
2. Treat the cells themselves as the objects being counted. Each cell is assigned a value equal to its particle number or density. The sum of these values is fixed by conservation of the total particle number.

A one-dimensional binary string gives a related model in which a cell can contain at most one particle. It is particularly useful for asking about the density in an arbitrary segment of the vessel.

The counting assumptions will be stated explicitly. In particular, the distribution obtained by assigning equal weight to indistinguishable-particle occupancy lists is not automatically the same as the spatial distribution produced by independently placing physical molecules uniformly in a vessel. The difference between these models is important.

## 1. Divide the vessel into cells

Imagine a vessel of volume \(V\), divided into \(k\) equal, non-overlapping cells. Their common volume is

$$
v=\frac{V}{k}.
$$

There are \(n\) particles in the vessel. Let \(n_i\) be the number of particles in cell \(i\). The occupancies satisfy

$$
n_i\geq 0,\qquad \sum_{i=1}^{k}n_i=n.
$$

The average occupancy per cell is

$$
\overline n=\frac{n}{k},
$$

and the average number density is

$$
\overline\rho=\frac{n}{V}.
$$

Thus \(\overline n=\overline\rho v\).

A cell need not contain exactly \(\overline n\) particles. The question is how likely a given pattern \((n_1,\ldots,n_k)\) is, and how strongly the occupancies fluctuate around their average.

The statement that the gas is uniform on a large scale does not mean that every small cell has exactly the same occupancy. It means that large departures from the average over sufficiently large regions are very unlikely.

## 2. Distinguishable particles placed in cells

First suppose that the \(n\) particles are individually identifiable. A microstate specifies the cell occupied by each particle. If every particle can occupy any of the \(k\) cells, the total number of microstates is

$$
k^n.
$$

We take all these assignments to have equal weight. This is the model of independent, uniformly distributed particle positions at the cell level.

### 2.1 Number of microstates for a specified occupancy list

Suppose cell 1 contains \(n_1\) particles, cell 2 contains \(n_2\), and so on. The number of assignments with this occupancy list is

$$
\boxed{
W(n_1,\ldots,n_k)=\frac{n!}{n_1!n_2!\cdots n_k!}.
}
$$

The probability of this particular occupancy list is therefore

$$
\boxed{
P(n_1,\ldots,n_k)
=
\frac{n!}{n_1!\cdots n_k!}\frac{1}{k^n},
\qquad \sum_i n_i=n.
}
$$

This is the multinomial distribution.

### 2.2 The most numerous occupancy list

The count is largest when the occupancies are as nearly equal as the integer constraint permits. To see the reason, suppose two cells have occupancies \(a\) and \(b\), with \(a\geq b+2\). Move one particle from the more populated cell to the less populated cell. The ratio of the new count to the old count is

$$
\frac{W(\ldots,a-1,\ldots,b+1,\ldots)}
{W(\ldots,a,\ldots,b,\ldots)}
=
\frac{a}{b+1}>1.
$$

The count increases. Therefore, at a maximum no two cell occupancies can differ by more than one.

If \(n\) is divisible by \(k\), the unique most numerous occupancy list is

$$
\boxed{n_1=n_2=\cdots=n_k=\frac{n}{k}.}
$$

If it is not divisible by \(k\), the most numerous lists have occupancies equal to either \(\lfloor n/k\rfloor\) or \(\lceil n/k\rceil\), with the numbers of each chosen to make the total \(n\).

This result concerns the most probable *complete occupancy list*. It does not say that every cell is exactly at its mean in every microstate.

### 2.3 Why a highly uneven arrangement is unlikely

Consider the extreme event that all \(n\) particles lie in one specified cell. There is just one assignment of the particle labels to that specified cell, out of \(k^n\) equally likely assignments. Thus

$$
\boxed{P(\text{all particles in a specified cell})=k^{-n}.}
$$

If we do not specify which cell contains them, there are \(k\) possible choices, so

$$
\boxed{P(\text{all particles in some one cell})=k^{1-n}.}
$$

More generally, let a region occupy a fraction \(f\) of the vessel volume. The probability that a particular particle is outside that region is \(1-f\). Since the particle placements are independent, the probability that the region contains no particles is

$$
\boxed{P(\text{region empty})=(1-f)^n.}
$$

For a region occupying half the vessel, this is \(2^{-n}\). It becomes extremely small when \(n\) is large.

The same argument shows why a region containing an unusually large fraction of all the particles is unlikely. If the region consists of a fraction \(f\) of the equal-volume cells, the number \(R\) of particles in it has the binomial distribution

$$
\boxed{
P(R=r)=\binom nr f^r(1-f)^{n-r}.
}
$$

Its mean and variance are

$$
\boxed{
\mathbb E[R]=nf,\qquad
\operatorname{Var}(R)=nf(1-f).
}
$$

The typical fluctuation is of order \(\sqrt{n}\), whereas the mean is of order \(n\). Consequently, the fractional fluctuation is of order \(1/\sqrt n\), and becomes small for a large number of particles.

For example, the standard deviation of the fraction \(R/n\) is

$$
\sqrt{\frac{f(1-f)}{n}}.
$$

This is the quantitative sense in which a large region has a nearly uniform particle density.

### 2.4 Fluctuations in the occupancy of one cell

For one specified cell, take \(f=1/k\). Its occupancy \(n_i\) is binomial:

$$
P(n_i=r)
=
\binom nr
\left(\frac1k\right)^r
\left(1-\frac1k\right)^{n-r}.
$$

Therefore,

$$
\boxed{
\mathbb E[n_i]=\frac nk,\qquad
\operatorname{Var}(n_i)=\frac nk\left(1-\frac1k\right).
}
$$

The occupancies of different cells are not independent, because their sum is fixed. For \(i\ne j\),

$$
\boxed{
\operatorname{Cov}(n_i,n_j)=-\frac{n}{k^2}.
}
$$

An increase in one cell's occupancy must be compensated by a decrease in the total occupancy of the remaining cells.

When \(n\) and \(k\) are both large with \(\rho=n/k\) fixed, the binomial distribution for one cell approaches a Poisson distribution:

$$
\boxed{
P(n_i=r)\longrightarrow e^{-\rho}\frac{\rho^r}{r!}.
}
$$

This is the familiar local-occupancy limit of independent uniform placement. It is not an exponential distribution in \(r\).

## 3. The binary-string model

There is another way to represent a spatial distribution. Divide a one-dimensional vessel into \(L\) small cells, each of which can be either empty or occupied by one particle. Write

- \(1\) if the cell is occupied;
- \(0\) if the cell is empty.

A configuration is then a string of \(L\) zeros and ones. If there are \(n\) particles, the string contains exactly \(n\) ones and \(L-n\) zeros.

For example,

$$
00101001010000010100
$$

is one possible string. The length \(L\) represents the vessel length in units of the small cell size. The density of occupied cells in the entire string is \(n/L\).

We assume that all choices of the \(n\) occupied sites are equally likely. There are

$$
\binom Ln
$$

such strings.

### 3.1 Density in a substring

Choose an arbitrary substring of length \(m\), where \(m\leq L\). Let \(R\) be the number of ones in it. The substring density is \(R/m\).

To obtain exactly \(r\) ones in the substring, choose \(r\) of its \(m\) sites to be occupied and choose the remaining \(n-r\) occupied sites from the \(L-m\) sites outside it. Hence

$$
\boxed{
P(R=r)
=
\frac{\binom mr\binom{L-m}{n-r}}{\binom Ln}.
}
$$

This is the hypergeometric distribution. Its mean is

$$
\boxed{\mathbb E[R]=m\frac nL.}
$$

Its variance is

$$
\boxed{
\operatorname{Var}(R)
=
m\frac nL\left(1-\frac nL\right)
\frac{L-m}{L-1}.
}
$$

The last factor accounts for the fact that the total number of ones in the whole string is fixed. If the substring is a small fraction of the whole string, this factor is close to one and the binomial approximation is appropriate.

The mean substring density is \(n/L\), the same as the density of the full string. Its variance is

$$
\boxed{
\operatorname{Var}\left(\frac Rm\right)
=
\frac{1}{m}\frac nL\left(1-\frac nL\right)
\frac{L-m}{L-1}.
}
$$

Thus, as the substring length \(m\) increases, its density fluctuates less around the full-string density. Large regions are much less likely to have a density very different from the overall density than are small regions.

### 3.2 Empty and unusually dense substrings

The probability that a specified substring of length \(m\) is completely empty is

$$
P(R=0)=\frac{\binom{L-m}{n}}{\binom Ln},
$$

provided \(n\leq L-m\); otherwise it is zero.

The probability that every site in the substring is occupied is

$$
P(R=m)=\frac{\binom{L-m}{n-m}}{\binom Ln},
$$

provided \(m\leq n\); otherwise it is zero.

These probabilities quantify the chance of a macroscopic empty stretch or a region with an unusually high density. The same method gives the probability of any specified range of substring densities by summing the hypergeometric probabilities over the corresponding integer values of \(r\).

The binary model imposes a one-particle-per-site restriction. It is therefore not the same as the unrestricted cell model in which a cell may contain any non-negative number of particles. It is a useful model in its own right, and a good way to study spatial fluctuations when the small cells are chosen so that double occupancy is excluded.

## 4. Indistinguishable particles in distinguishable cells

Now suppose that the particles are indistinguishable, while the \(k\) cells remain distinguishable by their locations. A complete arrangement is specified only by the occupancy list

$$
(n_1,n_2,\ldots,n_k),
\qquad
n_i\geq0,\qquad \sum_i n_i=n.
$$

There is no factor \(n!/\prod_i n_i!\) counting permutations of particle labels, because there are no particle labels in this model. Every occupancy list is one microstate.

The number of such lists, found by the stars-and-bars argument, is

$$
\boxed{
\Omega(n,k)=\binom{n+k-1}{k-1}.
}
$$

For the counting model in this section, we assign equal weight to each of these occupancy lists. This is a different assumption from independently placing labelled particles uniformly among the cells.

### 4.1 The most numerous distribution of cell occupancies

Although every complete occupancy list has equal weight, we can group the lists according to how many cells contain \(r\) particles.

Let \(g_r\) be the number of cells containing exactly \(r\) particles. Then

$$
g_r\geq0,\qquad
\sum_{r=0}^{n}g_r=k,\qquad
\sum_{r=0}^{n}r g_r=n.
$$

For a fixed list \((g_0,g_1,\ldots,g_n)\), the number of occupancy lists realizing it is

$$
\boxed{
W(\{g_r\})=\frac{k!}{\prod_{r=0}^{n}g_r!}.
}
$$

The \(k\) cells are distinguishable, so assigning the different occupancy values to the cells gives this multinomial count.

The probability of the occupancy histogram is proportional to this count:

$$
P(\{g_r\})
=
\frac{k!}{\prod_r g_r!}
\left[\binom{n+k-1}{k-1}\right]^{-1}.
$$

Thus the most probable histogram is the one that maximizes \(k!/\prod_r g_r!\), subject to the two constraints on the \(g_r\).

### 4.2 Large-\(k\) most probable occupancy distribution

Define the fraction of cells containing \(r\) particles by

$$
p_r=\frac{g_r}{k}.
$$

The constraints become

$$
\sum_{r=0}^{\infty}p_r=1,
\qquad
\sum_{r=0}^{\infty}r p_r=\rho,
\qquad
\rho=\frac nk.
$$

For large \(k\), Stirling's approximation gives

$$
\ln W
\simeq
-k\sum_{r=0}^{\infty}p_r\ln p_r.
$$

We therefore maximize \(-\sum_r p_r\ln p_r\) subject to normalization and the specified mean occupancy. Introducing multipliers \(a\) and \(\lambda\),

$$
\mathcal L
=
-\sum_r p_r\ln p_r
-a\left(\sum_r p_r-1\right)
-\lambda\left(\sum_r r p_r-\rho\right).
$$

Differentiation with respect to \(p_r\) gives

$$
-(\ln p_r+1)-a-\lambda r=0.
$$

Consequently,

$$
p_r=Ae^{-\lambda r}.
$$

Normalization requires \(\lambda>0\) and gives

$$
A=1-e^{-\lambda}.
$$

The mean occupancy is

$$
\rho
=
\sum_{r=0}^{\infty}r(1-e^{-\lambda})e^{-\lambda r}
=
\frac{e^{-\lambda}}{1-e^{-\lambda}}.
$$

Solving for \(e^{-\lambda}\),

$$
e^{-\lambda}=\frac{\rho}{1+\rho}.
$$

The most probable fraction of cells with occupancy \(r\) is therefore

$$
\boxed{
p_r
=
\frac{1}{1+\rho}
\left(\frac{\rho}{1+\rho}\right)^r,
\qquad r=0,1,2,\ldots
}
$$

This is a geometric distribution. It is the discrete counterpart of an exponential distribution.

If \(\rho\) is large and \(r\) is treated on a scale where a continuous approximation is suitable, then

$$
\left(\frac{\rho}{1+\rho}\right)^r
=
\left(1+\frac1\rho\right)^{-r}
\simeq e^{-r/\rho},
$$

and \(1/(1+\rho)\simeq1/\rho\). Thus

$$
\boxed{
p_r\simeq \frac1\rho e^{-r/\rho}.
}
$$

The typical occupancy scale is the mean \(\rho\), and the continuum approximation has the exponential form.

This derivation is directly analogous to the earlier large-\(N\) counting argument: the cells are now the objects being counted, the assigned value \(U_i\) is the occupancy \(n_i\), and conservation of total particle number is the constraint \(\sum_i U_i=n\).

### 4.3 Why this is not the same as uniform random placement of labelled particles

There are two distinct probability models:

- If each of \(n\) labelled particles independently chooses one of \(k\) cells with probability \(1/k\), the probability of an occupancy list is proportional to \(n!/\prod_i n_i!\). The occupancy of one cell is binomial and approaches a Poisson distribution at fixed \(n/k\).
- If each indistinguishable-particle occupancy list is assigned equal weight, the probability of every list is the same. Grouping these lists by occupancy histogram gives the geometric distribution derived above.

Indistinguishability alone does not specify a probability measure. The equal-weight assumption over occupancy lists is an additional modelling choice. In a physical gas, the appropriate counting measure depends on what is taken to be a microstate, on the accessible spatial and momentum states, and on the dynamical or ensemble assumptions. One should not replace the multinomial/Poisson model for independent uniform positions by the geometric model without stating the change in assumptions.

## 5. The cell-as-object description

The previous section suggests a useful reversal of viewpoint. Instead of treating the particles as objects distributed among cells, take the cells as the objects. There are \(k\) cells, and cell \(i\) is assigned the value

$$
U_i=n_i,
$$

the number of particles in that cell.

The conservation law is

$$
\boxed{\sum_{i=1}^{k}U_i=n.}
$$

This has exactly the same mathematical structure as a collection of \(k\) objects with an assigned non-negative integer value and a fixed total value. The values \(U_i\) are now local particle numbers rather than particle energies.

If we count assignments of the values \(U_i\) to the distinguishable cells, then a particular occupancy histogram has multiplicity

$$
W=\frac{k!}{\prod_r g_r!}.
$$

Maximizing this multiplicity at fixed \(k\) and fixed total \(n\) gives the geometric distribution found above.

The cell description is often the cleanest way to make the analogy with energy distributions. In the energy problem, one counts how many particles carry each allowed energy. Here one counts how many cells carry each allowed particle number. The mathematical role of the conserved sum is the same, but the physical meaning of the assigned value has changed.

If the cells have equal volume \(v\), the density in cell \(i\) is

$$
\rho_i=\frac{U_i}{v}.
$$

Since \(v\) is fixed, the distribution of cell densities has the same shape as the distribution of cell occupancies, with the horizontal scale divided by \(v\). In the large-\(\rho\) continuum approximation, the density distribution is exponential:

$$
p(\rho_i)\,d\rho_i
\simeq
\frac{1}{\overline\rho}
e^{-\rho_i/\overline\rho}\,d\rho_i,
\qquad \rho_i\geq0.
$$

Here this formula describes the equal-weight occupancy-list model and its continuum approximation, not the independent-position model of Section 2.

## 6. What the two models say about spatial uniformity

The two counting models make different predictions for the fluctuations of an individual small cell, but both illustrate the importance of specifying what is counted.

For independent uniform placement of labelled particles, a cell occupancy has mean \(\rho=n/k\) and variance approaching \(\rho\) in the large-\(n,k\) limit. Its distribution is approximately Poisson.

For equal-weight occupancy lists of indistinguishable particles, the large-\(k\) most probable fraction of cells with occupancy \(r\) is geometric. The corresponding geometric distribution has mean \(\rho\) and variance

$$
\operatorname{Var}(r)=\rho(1+\rho).
$$

The second model has larger occupancy fluctuations at the same mean. This is not a contradiction: the two models assign different weights to the possible occupancy lists.

There is also a distinction between a small cell and a large region. Even when individual cell occupancies fluctuate appreciably, the average density over many cells can be much more stable. In the independent-placement model, the number of particles in a region containing a fraction \(f\) of the volume has variance \(nf(1-f)\), so its fractional fluctuation decreases as the inverse square root of the number of particles in the region. In the binary-string model, the hypergeometric variance gives the corresponding result for a segment of sites.

Thus the apparent uniformity of a gas is a statement about density measured over sufficiently large regions. It does not require every microscopic cell to have the same occupancy.

## 7. Assumptions and limitations

The calculations above use idealized cells and explicit probability assignments.

1. The cells are equal in volume. For unequal cell volumes, the probabilities of a particle entering each cell are not equal, and the multinomial probabilities must use the corresponding volume fractions.
2. The independent-placement model neglects interactions and correlations between particle positions. It is a useful baseline model, not a complete description of a dense fluid.
3. The binary-string model permits at most one particle per site. It should not be used for a model in which multiple occupancy is allowed.
4. The equal-weight indistinguishable-occupancy model assigns equal probability to each integer occupancy list. This is a particular counting postulate, not a consequence of indistinguishability by itself.
5. The exponential form is a continuum approximation to a geometric distribution, and requires a suitable large-mean regime. At finite mean, the exact result is geometric and discrete.
6. The most probable occupancy histogram and the probability distribution of one cell are related but are not identical finite-size statements. The derivation of the geometric form is a large-\(k\) maximization over the fractions of cells with each occupancy.

These qualifications are part of the model. They allow the counting results to be used without confusing different notions of a microstate or different ways of weighting spatial arrangements.

## Summary

- Dividing a vessel into \(k\) equal cells turns a spatial distribution into an occupancy list \((n_1,\ldots,n_k)\) with fixed sum \(n\).
- For distinguishable particles independently placed uniformly, the occupancy-list probability is multinomial. Its most probable list is as even as possible, and one-cell fluctuations are binomial or approximately Poisson.
- A region occupying fraction \(f\) of the vessel is empty with probability \((1-f)^n\). Large deviations in the number of particles in a large region are strongly suppressed.
- A binary string with \(n\) ones among \(L\) sites gives a hypergeometric distribution for the number of particles in any chosen substring.
- If indistinguishable-particle occupancy lists are assigned equal weight, grouping them by the numbers of cells with each occupancy gives a geometric distribution of cell occupancies.
- At large mean occupancy, the geometric distribution approaches an exponential distribution.
- The cell-as-object formulation identifies cell occupancy with the assigned value \(U_i\) and total particle-number conservation with \(\sum_iU_i=n\).
- The Poisson and geometric results belong to different counting assumptions. Indistinguishability alone does not choose between them.
