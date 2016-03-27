This module creates stochastic simulations in continuous time suitable for discrete event simulation.

* Stochastic - Uses a random number generator to create a sequence of events whose probability distribution is well-defined but whose values change each time it is run.
* Continuous time - There isn't a clock-tick to the simulation, so events happen at the rate with which they are prescribed to happen. No two events happen at the same time. No events happen immediately after another event.
* Gillespie-type algorithm - This can perform chemical simulations using Gillespie algorithms, or any other kind of simulation where the rate for each transition is specified by a hazard rate.
* Non-constant hazard rates - Most Gillespie-type simulations specify each reaction with an exponential distribution, but these simulations can use Weibull, Gamma, or other distributions, including estimators of distributions measured in the field. They still fire correctly, according to Gillespie's algorithm.

## How do I create a simulation?

1. Create a [physical state](Physical-State) for the system.
1. Create [transitions which](Transitions) change that state.
   1. Each transition has a [hazard rate](Hazard-Rate).
   1. Each transition has a [firing operator](Firing-Operator).
1. Make an [observer](Simulation-Observer) for the simulation.
1. Tell it to [run](Running-a-Simulation).
