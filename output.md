The `<output>` elements are used to specify particular ways of writing the results of MASTER calculations to disk.  There are a number of different types of `<output>` elements, some of which only make sense for certain simulation types.

# JsonOutput

The most general type of output element is the `JsonOutput` type which is specified in the following way:
    <output spec='JsonOutput' fileName='STRING'/>
where the `fileName` attribute is used to specify the name of the output file.  As indicated by the name of the type, this output generates a JSON-formatted output file.  The precise contents of the file depend on the type of the simulation, however:

* For `Trajectory` simulations, the file contains a `t` element which is a vector of the times at which population sizes were recorded.  It contains additional elements (one for each population type) containing the population sizes at those times.

* For `Ensemble` simulations, the file contains a `trajectories` element which is a vector containing `t` elements and population type elements for each of the populations generated.

* For `EnsembleSummary` simulations, the file contains a `t` element which is a vector of times at which the moments were estimated, as well as additional elements (one for each moment) containing the moment estimates themselves.

* The `InheritanceTrajectory` simulation type results in a similar output file to that of the `Trajectory` type, with the caveat that the population sizes and times elements will contain no entries unless the `samplePopulationSizes` attribute of that simulation type is "true".

* Likewise, the `InheritanceEnsemble` simulation type results in a similar output file to that of the `Ensemble` type, provided `samplePopulationSizes` is set to "true".

# NewickOutput

The `NewickOutput` output element is applicable only to those simulations that result in inheritance graphs.  It is specified in the following way:
    <output spec='NewickOutput' fileName='STRING' reverseTime='BOOLEAN'/>
where the `fileName` attribute specifies the name of an output file and `reverseTime` determines whether the graph should be read in forward or reverse time.  The contents of the resulting file again depend on the type of simulation:

* For `InheritanceTrajectory` simulations, the file has only one line containing, in general, an [extended Newick](http://www.biomedcentral.com/1471-2105/9/532/) representation of the inheritance graph.  In the special case that the graph is tree-like in the time-direction specified, this reduces to the standard Newick representation.

* For `InheritanceEnsemble` simulations, the output file consists of multiple lines, each containing an extended Newick string corresponding to a member of the inheritance graph ensemble. 

# NexusOutput