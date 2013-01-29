The previous tutorials have focused on the stochastic simulation of population size dynamics.  We now turn to the second major application of MASTER: inheritance graph simulation.  Simply put, MASTER allows one to combine the "reaction" description of a stochastic population process with information about which reactant individual parents which product individual.  This additional information can then be used to simulate trees or graphs representing the inheritance relationships between a subset of the individuals in the model, *in conjunction* with the simulation of the population size dynamics.

To illustrate this, we use the stochastic SIR model from epidemiology.  This model involves a population of humans or animals divided into three compartment: the S compartment containing individuals currently _susceptible_ to a contagious disease, the I compartment containing individuals currently _infected_ with the disease, and the R compartment containing individuals which have _recovered_ from the disease.  Individuals in these compartments are subject to two distinct processes.  Firstly, the infection process takes place at rate ![beta](http://latex.codecogs.com/gif.latex?%5Cinline%20%5Cbeta) and requires interaction between a susceptible and an infected individual and produces a second infected individual:

![Infection](http://latex.codecogs.com/gif.latex?S%20&plus;%20I%20%5Coverset%7B%5Cbeta%7D%7B%5Clongrightarrow%7D%202I)

Secondly, the recovery process occurs at rate ![gamma](http://latex.codecogs.com/gif.latex?%5Cinline%20%5Cgamma) and involves an infected individual spontaneously recovering and moving to the R compartment:

![Recovery](http://latex.codecogs.com/gif.latex?I%20%5Coverset%7B%5Cgamma%7D%7B%5Clongrightarrow%7D%20R)

Note that while the above reactions are sufficient to describe the stochastic dynamics of the population sizes, they in no way specify which (if any) reactants are parents of each of the products.  For instance, should we consider the incoming I and S individuals to _both_ be parents of the newly infected individual?  In terms of the animals involved, it may make sense to consider a continuous lineage crossing from S to I at this point, seeing as the conversion represents a single animal becoming infected.  In terms of the pathogen, however, it may instead make sense to consider the I reactant as the parent of both infected products, as this represents the path of infection transmission.

Due to this ambiguity, it is clear that additional information beyond the given reaction scheme is required in order to construct an inheritance tree or graph.  We show how to specify this information in MASTER below.

# Input file

To generate an inheritance graph or tree, we make use of the [[InheritanceTrajectory|InheritanceTrajectory specification]] calculation type.  The outer XML elements are:
```xml
<beast version='2.0' namespace='master.beast:beast.core.parameter'>
  <run spec='InheritanceTrajectory'
       samplePopulationSizes="true">

  </run>
</beast>
```
The inheritance trajectory `<run>` element takes similar attributes to that of the regular trajectory calculation type.  The difference here is the inclusion of the `samplePopulationSizes` attribute which, when set to "true", causes MASTER to record population size dynamics in addition to the inheritance graph.

## Model

The model specification is structurally very similar to that of [[trajectory|Trajectory specification]], [[ensemble|Ensemble specification]] and [[ensemble summary|EnsembleSummary specification]] calculation types.  The primary difference is that the model here must be of type [[InheritanceModel||model (inheritance)]], and the `<reaction>` elements must be of type [[InheritanceReaction|reaction (inheritance)]].
```xml
<model spec='InheritanceModel' id='model'>
  <population spec='Population' id='S' populationName='S'/>
  <population spec='Population' id='I' populationName='I'/>
  <population spec='Population' id='R' populationName='R'/>
      
  <reaction spec='InheritanceReaction' reactionName="Infection" rate="0.005">
    S + I -> 2I
  </reaction>
  <reaction spec='InheritanceReaction' reactionName="Recovery" rate="0.2">
    I -> R
  </reaction>
</model>
```

## Initial state

```xml
<initialState spec='InitState'>
  <populationSize spec='PopulationSize' population='@S' size='199'/>
  <lineageSeed spec='Individual' population='@I'/>
</initialState>
```

## End condition

```xml
<lineageEndCondition spec='LineageEndCondition' nLineages="0"/>
```

## Output options

```xml
<output spec='NewickOutput' fileName='SIRTree_output.newick'/>
<output spec='NexusOutput' fileName='SIRTree_output.nexus'/>
<output spec='JsonOutput' fileName='SIRTree_output.json'/>
```

## Other notes and complete input file

```xml
<beast version='2.0' namespace='master.beast:beast.core.parameter'>
  <run spec='InheritanceTrajectory'
       samplePopulationSizes="true">

    <model spec='InheritanceModel' id='model'>
      <population spec='Population' id='S' populationName='S'/>
      <population spec='Population' id='I' populationName='I'/>
      <population spec='Population' id='R' populationName='R'/>
      
      <reaction spec='InheritanceReaction' reactionName="Infection" rate="0.005">
	S + I -> 2I
      </reaction>
      <reaction spec='InheritanceReaction' reactionName="Recovery" rate="0.2">
	I -> R
      </reaction>
    </model>
    
    <initialState spec='InitState'>
      <populationSize spec='PopulationSize' population='@S' size='199'/>
      <lineageSeed spec='Individual' population='@I'/>
    </initialState>

    <!-- Simulation will terminate when no lineages remain -->
    <lineageEndCondition spec='LineageEndCondition' nLineages="0"/>
    
    <output spec='NewickOutput' fileName='SIRTree_output.newick'/>
    <output spec='NexusOutput' fileName='SIRTree_output.nexus'/>
    <output spec='JsonOutput' fileName='SIRTree_output.json'/>
  </run>
</beast>
```

# Visualization