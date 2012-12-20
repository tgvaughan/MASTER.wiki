In inheritance simulations (defined using [[InheritanceTrajectory|InheritanceTrajectory-specification]] and [[InheritanceEnsemble|InheritanceEnsemble-specification]] specifications), _lineages_ descending from separately introduced individuals are simulated _in addition_ to the total population sizes.  The `<lineageSeed>` element is used to specify an individual to seed such a lineage.  It takes the following form:

    <lineageSeed spec='Individual'
                 time='DOUBLE'>
      <population>
    </lineageSeed>

The [[population]] element specifies the population to which the individual belongs.  The optional `time` attribute specifies the time at which the lineage seed is introduced, with the default value being 0.0: the start of the simulation.

It is important to understand that the lineage seeds are _added_ to the existing population when they are introduced.  (This is necessary, as there is no way to guarantee that a particular population will not have gone extinct by the chosen seed time.)  Thus, if an initial state uses a `<populationSize>` element to specify that population `X[0]` has an initial size of 100, but a `<lineageSeed>` element is used to introduce a lineage seed in that same population at t=0, the total size of the starting population will be 100+1=101.