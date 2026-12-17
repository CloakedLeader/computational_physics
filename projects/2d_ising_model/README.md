# The Two Dimensional Ising Model

## Introduction, Background and Physical Model

The two dimensional Ising model is a model used to study magnetisation. It is one of two common magnetic models, the other being the Heisenberg model. In the Ising model we have a lattice of points (which estimate the continuum) and each site either has spin up or spin down (represented as $1$ or $-1$ in the code). In contrast to the Heisenberg magnet where each site has a degree of freedom to point in any direction along the two dimensional plane. 

We choose to study the two dimensional Ising model because it has an exact analytic solution and as such we can easily check the validity of our simulations and results.

The Ising magnet has a Hamiltonian that depends on both the nearest neighbour interactions and interactions with an external magnetic field.

$$
\mathcal{H} = -J\sum_{<i,j>}\sigma_i \sigma_j - h\sum_i \sigma_i
$$

For these simulations we ignore the presence of an external magnetic field and as such we set $h = 0$. The sum over $<i,j>$ is over all the adjacent sites, so for each site we include the interaction between that and the four neighbours; up, down, left and right.

In these simulations we have imposed periodic boundary conditions on the system so that if we go to the right of the rightmost site we end up at the leftmost site on that row.

## Metropolis Algorithm and Implementation

To simulate the behaviour of this magnet we apply the Metropolis algorithm which is an example of a Monte Carlo method. It involvest taking random sites and calculating the change in the energy of the system, $\Delta E$, were we to flip the spin of that site. If the change is zero or negative (i.e. it decreases the energy of the system) then we accept the flip and carry on. Otherwise, we accept the change with a probability given by the Boltzmann factor $e^{-\beta\Delta E}$. To do this numerically we produce a random number between zero and one, and only accept the change if the random number is less than the Boltzman factor. Such a process is repeated as many times as the number of sites in the lattice which is called one sweep (since the positions are random, one site can be flipped multiple times per sweep and some sites may not be touched).

One part of the simulation is to start with a series of equilibration sweeps, these take the lattice from a completely random initial state to one that roughly samples of the Boltzmann distribution. The reason we cannot just start with a boltzman distribution and skip equilibration is because we don't know the normalisation factor $\mathcal{Z}$ which comes from a sum over all possible lattices, which is very large due to there being $2^{L^2}$ configurations. Instead, the nature of the Metropolis algorithm which evolves the lattice means that the overall normalisation $\mathcal{Z}$ is not needed. For some configuration $\mathcal{s}$ we have

$$
\frac{P(\mathcal{s}_{new})}{P(\mathcal{s}_{old})} = \frac{e^{-\beta E_{new}} / \mathcal{Z}}{e^{-\beta E_{old}} / \mathcal{Z}} = e^{-\beta \Delta E}
$$
which is exactly the probability we use to decide if we flip a spin. Therefore, the equilibration sweeps are indeed neccesary to get the lattice to a state that is physically meaninful for studying thermodynamic quantities, which are explained in the next section.

## Physical Observables

The observables we extract from the system are the basic thermodynamic variables of energy and magnetisation. The magnetisation is the order parameter for the system and describes the state of the system (ferromagnet vs. paramagnet) depending on whether the temperature is above or below the critical temperature. The energy is rather simple and comes from the Hamiltonian of the system.


Once equilbration has completed, we continue to extract the magnetisation and energy so that we can measure it across different temperatures to observe the phase transition and study the physical behaviour of the magnet.  

### Measuring the Observables

To actually measure the magnetisation we sum the values at each of the lattice sites.

The energy is more complicated as it comes from the interactions between neighbouring lattice sites as can be seen from the Hamiltonian. To calculate the energy of the lattice we look at every site and calculate its neighbour interaction, however, if we do this naively for each four neighbouring sites we will be doubly counting some interactions. Therefore, we only look at the right and down neighbours for each site, which perfectly covers each pair.

## Numerical Validation

#### Match to Onsager's Solution

To measure accuracy to theoretical results I computed the mean energy per spin across different temperatures far from the critical point and averaged over $20$ independently seeded runs. These were compared with Onsager's explicit solution given by
$$
-J \coth\left(\frac{2J}{T}\right)\left(
    1 + \frac{2}{\pi}\left(2\tanh^2\left(\frac{2J}{T}\right) - 1\right)\mathcal{K}(k) 
\right)
$$
where $\mathcal{K}(k)$ is given by the complete elliptic integral of the first kind, given by
$$
\mathcal{K}(k) = \int_0^{\frac{\pi}{2}} \frac{\mathrm{d}x}{\sqrt{1 - k^2\sin^2(x)}}
$$ 
with the parameter $k$ defined as
$$k = 2\frac{\sinh\left(\frac{2J}{T}\right)}{\cosh\left(\frac{2J}{T}\right)^2}$$.

The results of the simulations are given in the figure below


![Agreement with Onsager's solution](figures/onsager-comparison.png)

As we can see, the calculated average energies per spin greatly agree with the exact solutuion with very small error bars. The only outlier is the lowest temperature run of $T = 1.5$. Upon further investigation by running 20 simulations of different seeds at $T = 1.5$, of these 20 simulations 9 runs ended up in striped states. These are lattices where there is clearly two different domains, seen as stripes when one prints out the lattices exactly. Since we invesigating behaviour below the critical temperature we would expect a uniform lattice of one kind of spins with only a few ($< 1\%$) pointing the other way. Since striped situations are certainly not this they are causing the anomalous average energy for the low temperature states.

To fix this, I implemented a Wolff cluster update during equilibration which updates an entire cluster of the same spins, following the same structure as the Metropolis algorithm, every 100 sweeps. This maintains the Metropolis simulation but also helps stop striped states from skewing measurement data.

After implementing this algorithm to remove striped states I re-ran the simulations to confirm that the numerical simulation follows Onsagers solution. As you can see from the diagram below the low temperture simulation now lies directly on the curve. Hence, striping was indeed the issue and has now been remedied.


![Agreement with Onsager's solution with Wolff clusters](figures/onsager-comparison-with-wolff.png)

#### Convergence Across Independent Runs

To investigate statistical convergence, $20$ independently seeded Metropolis simulations were performed for each measurement length, ranging from $100$ to $100,000$ sweeps. Each simulation used a $4\times 4$ lattice at $T = 2.0$, following $10,000$ equilibration sweeps.

The energies were compared against an exactly computed mean energy (only possible for small lattice sizes).

The standard deviation of the estimated mean energies decreased consistently as the number of measurement sweeps increased. At $100$ sweeps, the standard deviation was approximately $1.238$ compared with $0.0399$ at $100,000$ sweeps.

This representts a reduction by a factor of around $31$, in close agreement with the theoretical expectation of $\sqrt{1000} \approx 31.6$ for a $1,000$ fold increase in the number of measurements.

Moreover, for sufficiently long simulations, the standard deviation of the Monte Carlo estimator is expected to scale approximately as

$$\sigma_{\overline{E}} \propto N^{-\frac{1}{2}}$$

where $N$ is the number of measurement sweeps.

To investigate this relationship, the measured standard devations were plotted against the number of measurement sweeps on logarithmic axes, alongisde a reference curve for the $-\frac{1}{2}$ power scaling law.

![Standard deviation convergence](figures/ising-convergence.png)

As we can see, the measured results closely follow the expected scaling, with a gradient of $-0.502$ - incredibly close to the theoretical relationship.

Although the absolute error between the Monte Carlo mean and the exact mean fluctuated between measurement lengths, all estimates remained within two standard errors of the exact result.

These results support the conclusion that my Metropolis algorithm implementation correctly reproduces the equilibrium average energy of the $4\times 4$ Ising model, within statistical precision of simulations.


## Phase Transition and Finite-Sized Affects

## Results and Discussion


