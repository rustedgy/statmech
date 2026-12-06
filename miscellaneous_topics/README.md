# Statistical Mechanics: Principles and Applications

This is a developing book of self-contained chapters on the concepts, methods, and applications of statistical mechanics. The organization is thematic rather than tied to a particular lecture series. Part and chapter numbers are intentionally omitted so the structure can evolve as the book grows.

## How the book is organized

### Part I — Foundations and Ensembles

- [Notation and Symbols](notation_and_symbols.md) — a reference for common symbols, ensemble conventions, and sign choices.
- [Microstates, Macrostates, and the Microcanonical Ensemble](from_microstates_to_statistical_ensembles.md) — introduce microscopic configurations, macroscopic constraints, multiplicity, equal a priori probabilities, and Boltzmann entropy.
- [Temperature and Thermal Equilibrium](temperature_from_statistical_mechanics.md) — develop the entropy-slope definition of temperature, equilibrium energy sharing, finite-size entropy conventions, and negative temperatures.
- [The Canonical Ensemble and the Boltzmann Distribution](canonical_ensemble_boltzmann_distribution.md) — derive the canonical weight from a large heat reservoir and normalize it with the partition function.
- [Partition Function and Thermodynamic Potentials](partition_function_thermodynamics_generator.md) — derive energy, free energy, entropy, pressure, and heat capacity from the partition function.
- [Grand Canonical Ensemble and Chemical Potential](grand_canonical_ensemble_chemical_potential.md) — derive the particle-exchange weight, grand partition function, thermodynamic potentials, and particle-number fluctuations.
- [Two-Level Systems and the Schottky Anomaly](two_level_system_schottky_anomaly.md) — apply canonical methods to level occupations, internal energy, degeneracy, and the characteristic heat-capacity peak.

### Supplementary Mathematical Tools

- [Indicator Functions](indicator_functions_statmech.md) — use zero-or-one functions to express events, count objects, restrict partition sums, and compute probabilities.

### Part II — Classical and Quantum Statistics

- [Equipartition of Energy](equipartition_of_energy.md) — derive the classical quadratic theorem and its generalization to power-law energy terms.
- [Spatial Distributions of Particles in a Vessel](particles_in_a_vessel_spatial_distributions.md) — compare distinguishable-particle placement, binary-string fluctuations, and equal-weight indistinguishable-particle occupancy counting.
- [Maxwell–Boltzmann Statistics](maxwell_boltzmann_statistics.md) — derive the classical occupation distribution from state counting and entropy maximization.
- [Maxwell–Boltzmann Speed Distribution](maxwell_boltzmann_speed_distribution.md) — derive molecular speed distributions and characteristic speeds from the thermal velocity distribution.
- [Bose–Einstein Statistics](bose_einstein_statistics_derivation.md) — derive the occupation distribution for bosons from state counting and entropy maximization.
- [Bose–Einstein Condensation in the Ideal Gas](bose_einstein_condensation_ideal_gas.md) — derive the critical temperature and condensate fraction for the uniform three-dimensional ideal Bose gas.
- [Fermi–Dirac Statistics](fermi_dirac_statistics_derivation.md) — derive the occupation distribution for fermions from state counting and entropy maximization.

### Part III — Applications to Matter and Radiation

- [Blackbody Radiation and Planck's Law](blackbody_radiation_planck_law.md) — derive the thermal radiation spectrum from electromagnetic mode counting and Bose–Einstein occupation.
- [Paramagnetism](paramagnetism_canonical_ensemble.md) — derive magnetization, Curie's law, internal energy, and heat capacity for independent magnetic moments.
- [Ising Model and Ferromagnetism](ising_model_ferromagnetism.md) — extend independent spins to interacting spins, mean-field theory, and spontaneous magnetic order.
- [Liquid–Gas Phase Transitions and Condensation](liquid_gas_phase_transitions_condensation.md) — connect intermolecular interactions to the van der Waals equation, critical point, phase coexistence, metastability, and nucleation.
- [Einstein Model of a Solid](einstein_model_of_a_solid.md) — derive vibrational thermodynamics and quantum heat capacity; identify the low-temperature limitation.
- [Debye Model of a Solid](debye_model_of_a_solid.md) — derive the phonon density of states and heat capacity, including the low-temperature cubic law.

### Part IV — Stochastic Processes and Relaxation

- [Markov Processes](markov_processes_statmech.md) — introduce Markov chains, transition rates, the master equation, stationary distributions, detailed balance, and thermal relaxation.
- [Newton's Law of Cooling](newtons_law_of_cooling_statmech.md) — connect near-equilibrium energy relaxation, detailed balance, linear response, and the cooling law.

## Sources and limitations

These chapters are original study notes, not transcripts of a particular textbook or lecture. Their derivations aim to make assumptions and intermediate steps explicit, but they are not a substitute for checking a result against a standard reference or the conventions used in a particular course.

Useful references for cross-checking include:

- R. K. Pathria and Paul D. Beale, *Statistical Mechanics*, 3rd edition — ensembles, partition functions, and quantum statistics.
- F. Reif, *Fundamentals of Statistical and Thermal Physics* — entropy, equilibrium, statistical ensembles, and thermodynamic relations.
- C. Kittel and H. Kroemer, *Thermal Physics*, 2nd edition — ensembles, paramagnetism, and quantum statistics.
- K. Huang, *Statistical Mechanics*, 2nd edition — statistical distributions and interacting systems.
- J. P. Hansen and I. R. McDonald, *Theory of Simple Liquids* — microscopic liquid-state statistical mechanics and intermolecular correlations.
- P. G. Debenedetti, *Metastable Liquids: Concepts and Principles* — metastability and nucleation.
- C. Kittel, *Introduction to Solid State Physics* — lattice vibrations and the Einstein and Debye models.
- N. W. Ashcroft and N. D. Mermin, *Solid State Physics* — phonons and low-temperature heat capacity.

Model limitations matter: the Ising and van der Waals mean-field treatments are approximations; the Einstein and Debye models idealize the vibrational spectrum; the classical equipartition theorem does not capture quantum freeze-out; and Newton's law of cooling assumes a suitable near-equilibrium regime with an approximately constant effective heat-transfer coefficient. Results may also depend on dimensionality, boundary conditions, whether energy is measured with or without zero-point contributions, and the definitions of intensive variables. Where a chapter adopts a simplified model, read its assumptions before applying its formula to a real material or experiment.

The references above are suggested verification sources, not a claim that every equation in these notes has been independently checked against every edition. Corrections and source-specific caveats are welcome through issues or pull requests.
