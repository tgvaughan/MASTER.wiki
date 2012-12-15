MASTER inherits its XML format from [BEAST 2](http://code.google.com/p/beast2/).  Every MASTER XML file must therefore begin with

    <beast version='2.0' namespace='beast.core.parameter:master.beast'>

and end with the closing element tag `</beast>`.  This outermost element must contain the following element:

    <run spec='Trajectory|Ensemble|EnsembleSummary|InheritanceTrajectory'>
        <!-- Simulation specification -->
    </run>

The value of the attribute `spec` determines which type of simulation to run.