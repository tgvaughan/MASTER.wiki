In this second tutorial we explore some of the more advanced features of the MASTER stochastic population dynamics simulation engine.  Specifically, we demonstrate how to

1. simulate under a model composed of an internally structured populations,
2. alter the stochastic simulation algorithm used,
3. estimate moments using many independent stochastic realizations, and
4. set up state-dependent simulation end conditions.

To explore these features, we consider a model involving a number of distinct demes each of which is subject to a stochastic logistic model similar to that used in [[tutorial 1]]:

![birth](http://latex.codecogs.com/gif.latex?X_i%20%5Coverset%7B%5Clambda_i%7D%7B%5Clongrightarrow%7D2X_i)

![death_nonlinear](http://latex.codecogs.com/gif.latex?2X_i%20%5Coverset%7B%5Cgamma_i%7D%7B%5Clongrightarrow%7D%20X_i)

![death_linear](http://latex.codecogs.com/gif.latex?X_i%20%5Coverset%7B%5C\eta_i%7D%7B%5Clongrightarrow%7D%200)

There are two clear differences to the previous model.  Firstly, all reactants and products carry a subscript indicating that they represent individuals belonging to the deme "i".  (The rates also carry this subscript allowing for variation of these rates between demes.)  Secondly, we have included a linear decay reaction describing the non-competitive spontaneous death of individuals within the deme.

In addition to the within-deme reactions, the model also allows for the movement of individuals between demes i and j via the following stochastic migration process:

![migration](http://latex.codecogs.com/gif.latex?X_i%20%5Coverset%7Bm_%7Bij%7D%7D%7B%5Clongrightarrow%7DX_j)

The notation ![m_ij](http://latex.codecogs.com/gif.latex?%5Cinline%20m_%7Bij%7D) is used to indicate that the inter-deme migration rates are in general non-uniform and in particular that each direction may have a distinct rate.

# Input file specification

As in the previous tutorial, we begin by specifying the overall type of calculation we would like MASTER to perform.  In this case, we intend to estimate moments of the population sizes by averaging functions of these sizes over many independent stochastic simulations.  MASTER provides a specific calculation type for this purpose: the `EnsembleSummary`.  It is specified using the following `<run>` element, which is contained within the `<beast>` element exactly as before.
```r
<beast version='2.0' namespace='master.beast:beast.core.parameter'>    
  <run spec='EnsembleSummary'
       simulationTime='10'
       nSamples='1001'
       nTraj='5000'>

  </run>
</beast>
```
When specifying an `EnsembleSummary`, the `<run>` element must be given two additional attributes in addition to `simulationTime`.  The first, `nSamples` is used to specify the number of evenly spaced time points at which the population sizes will be recorded and moments will be estimated.  The second, `nTraj` specifies the number of statistically independent simulations to perform.

The 

## Model

The 

## Initial state

## Moments

## Stochastic algorithm specification

## End condition

## Complete input file

# Output visualization
