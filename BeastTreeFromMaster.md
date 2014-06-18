A `BeastTreeFromMaster` simulation is identical in almost every way to
an `InheritanceTrajectory` simulation. For an example of its use, see
[BeastTreeFromMasterExample.xml](https://github.com/CompEvol/MASTER/blob/master/examples/BeastTreeFromMasterExample.xml)
in the `examples/` directory.

The main difference is that
this type is specifically designed to initialise BEAST Tree objects.
It is defined using the following element:

```xml
    <tree spec='BeastTreeFromMaster'
         simulationTime="DOUBLE"
         samplePopulationSizes="BOOLEAN"
         nSamples="INTEGER"
         sampleAtNodesOnly="BOOLEAN"
         seed="INTEGER"
         recordTrajLogP="BOOLEAN"
         verbosity="INTEGER"
         reverseTime="BOOLEAN"
         collapseSingletons="BOOLEAN">

      <!-- Model -->

      <!-- Initial State -->

      <!-- Population End Conditions-->

      <!-- Lineage End Conditions -->

      <!-- Leaf-count End Conditions -->

      <!-- Inheritance Post-Processors -->

      <!-- Leaf-count Post-Simulation Conditions -->

      <!-- Outputs-->

      <!-- Optional alignment -->

    </tree>
```

Note that unlike standard simulation types, the element which has
`BeastTreeFromMaster` as its `spec` attribute is not named `<run>`.
Instead, the name of the element depends on its context within the
BEAST 2 XML file.  The `BeastTreeFromMaster` object can be used
wherever a BEAST Tree is expected.

The `simulationTime` attribute specifies the length of time the
simulation is run for.  This becomes a _maximum_ time when other
explicit end conditions are included.

The `samplePopulationSizes` attribute determines whether population
sizes will be recorded along with inheritance information.  If set to
true, the `nSamples` attribute sets a fixed number of evenly spaced
times at which population size samples will be recorded.  If
`nSamples` is left undefined, population sizes are sampled following
every simulated reaction - unless `sampleAtNodesOnly` is set to
"true", in which case population sizes are sampled only when new nodes
are created in the inheritance graph.

If provided, the values of the `seed` attribute is used to initialize
the random number generator.  If this is absent, a different seed is
selected every time the simulation is run.

The optional `recordTrajLogP` attribute is used to tell MASTER to
compute the probability density of the simulated population size
trajectory. These densities will be approximate if an approximate
stochastic integration [[stepper]] is used.  Furthermore, be aware
that these are _trajectory_ densities rather than inheritance graph
densities.  The resulting density is recorded in any JSON [[output]]
element.  The default value of this attribute is "false".

The `verbosity` attribute determines the amount of descriptive output
to send to the screen during the simulation, on a scale of 0-3 where 0
means no output causes a maximum amount of output to be displayed.

The `reverseTime` attribute specifies whether the simulated tree is to
be read in reverse time when the BEAST Tree object is generated. The
default is TRUE.

The `collapseSingletons` attribute specifies whether nodes with single
children (generated, for instance, by a migration process) should be
removed from the tree before it is passed over to BEAST. The default is TRUE.

The following elements are described in detail on their own pages:
* [[Model|model]]
* [[Initial State|initialState]]
* [[Population End Conditions|populationEndCondition]]
* [[Lineage End Conditions|lineageEndCondition]]
* [[Leaf-count End Conditions|leafCountEndCondition]]
* [[Inheritance Post-Processors|inheritancePostProcessor]]
* [[Leaf-count Post-Simulation Conditions|leafCountPostSimCondition]]
* [[Outputs|output]]

If an `<alignment>` element is included, the leaf nodes of the tree
will be associated with the taxa the alignment contains. (For
backward-time coalescent simulations, the `label` attribute of each
[[lineageSeed]] should match the taxon id of the corresponding taxon.)

Note that only the model and initial state are absolutely mandatory -
all other elements and attributes are optional.  However, certain
combinations of elements and attributes do not make sense.  In
particular, an error will be raised if `simulationTime` is unspecified
and no end conditions are included, as this will result in an unending
calculation.

