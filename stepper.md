Each MASTER simulation invokes the use of a particular "stepper": an algorithm for stochastically incrementing the system state.  (This is an abstraction of the concept of a stochastic integrator to include algorithms which increment the state by a well-defined amount but increment the time by an unknown amount.)

The stepper is set by use of a `<stepper>` element.  MASTER currently implements two distinct steppers: Gillespie's stochastic simulation algorithm (SSA) and Gillespie's tau-leaping algorithm.  The SSA can be specified in the following way:

```xml
    <stepper spec='GillespieStepper' />
```

while the tau-leaping algorithm is specified using:

```xml
    <stepper spec='TauLeapingStepper' stepSize="DOUBLE" />
```

where the `stepSize` attribute fixes the size of the finite time-steps used in the tau-leaping stochastic integration algorithm.  As tau-leaping is only exact in the small time step limit, one should take care to check for convergence by comparing results obtained by using different step sizes.