MASTER inherits its XML format from [BEAST 2](http://code.google.com/p/beast2/).  Every MASTER XML file must therefore begin with

```xml
<beast version='2.0' namespace='beast.core.parameter:master.beast'>
```

and end with the closing element tag `</beast>`.  This outermost element must contain the following element:

```xml
<run spec='Trajectory|Ensemble|EnsembleSummary|InheritanceTrajectory|InheritanceEnsemble'>
    <!-- Simulation specification -->
</run>
```

The value of the attribute `spec` determines which type of simulation to run. There are currently 5 distinct simulation types.  While the overall format of the simulation specification is very similar for each type, there are differences.  We will therefore introduce each separately in the following pages:

1. [[Trajectory specification]] - single population size simulations
2. [[Ensemble specification]] - multiple population size simulations
3. [[EnsembleSummary specification]] - multiple population size simulations, with on-the-fly estimation of summary statistics.
4. [[InheritanceTrajectory specification]] - single simulation including (not limited to) inheritance graph generation
5. [[InheritanceEnsemble specification]] - multiple inheritance graph simulations