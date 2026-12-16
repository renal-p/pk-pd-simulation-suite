# Systems Pharmacology & Pharmacokinetics Portfolio (`/pk-pd-simulation-suite`)

This repository contains Python and Julia notebooks tracking drug clearance, multi-compartment distribution, and biochemical reactions.

## Project Frameworks

* **foundational_decay_model.ipynb**: A Jupyter notebook simulating 1st-order drug elimination in Python, using the standard exponential decay formula. 
* **linear_3_compartment_model.jl**: A Pluto notebook solving a linear 3-compartment system in matrix form following an IV bolus using DifferentialEquations.jl. Uses an arrowhead matrix structure to map the distribution pathways between the central compartment and peripheral tissues.
* **non_linear_3_compartment_model.jl**: A Pluto notebook utilizing non-linear differential equations with Michaelis-Menten clearance. Solved the stiff system the Rosenbrock23 method.
* **interactive_ternary_allosteric_model.jl**: A Pluto notebook modeling allosteric ligand-receptor-modulator binding kinetics with a stiff solver (`Rosenbrock23`). Features an interactive slider to adjust the initial conditions concentration of the modulator.
* **interactive_huang_ferrell_mapk_model.jl**: A Pluto notebook implementing the foundational Huang-Ferrell ultrasensitive MAPK signaling cascade using chemical reaction network (CRN) DSL syntax via `Catalyst.jl`. It  programs all 10 mass-action dual-phosphorylation loops, metabolic complexes, and phosphatase reactions using parameters from BioModels entry BIOMD0000000009. The system solves a complex, 22-variable ODE network using an adaptive non-stiff solver (`Tsit5()`). It integrates an interactive logarithmic slider layout to manipulate upstream enzyme $E_1$ concentrations in real time, visually capturing the highly non-linear, zero-order ultrasensitive "all-or-none" switch behavior of downstream doubly-phosphorylated MAPK ($MAPK\text{-}PP$).
* **first_pass_metabolism.jl**: A Pluto notebook that simulates first-pass metabolism featuring a 7 compartment gut model with absorption and transit, enterocyte metabolism, liver metabolism, with systemic circulation. Uses DiffEqCallBacks.jl such that the solver remains in the positive domain. Modelled using ModelingToolKit.jl. and OrdinaryDiffEq.jl.

### Non-Linear Bayesian Parameter Estimation Suite

A two-part computational pipeline developed in Julia to generate synthetic pharmacokinetic (PK) data with analytical noise and back-calculate true physiological parameters using Markov Chain Monte Carlo (MCMC) sampling.

* **3_compartment_model_bayesian_parameter_estimation_mock_data_generator**: A Pluto notebook that models linear drug elimination in a 3 compartment system. It injects realistic Gaussian analytical measurement noise into a stiff ODE system solved via (`AutoTsit5(Rosenbrock23())`) to compile a reproducible, time-series reference dataset using `DataFrames.jl` and `CSV.jl`.
* **3_compartment_model_MTK_bayesian_parameter_estimation**: A Pluto notebook executing an inverse problem workflow. It utilizes `Turing.jl` and the No-U-Turn Sampler (NUTS) algorithm to reconstruct the 6 true hidden physiological parameters (volumes and clearances) from the noisy mock dataset. It incorporates custom log-probability penalties (`-Inf` returns) to enforce structural constraints,  and validates model accuracy against true trajectories and R̂-hat metrics.
