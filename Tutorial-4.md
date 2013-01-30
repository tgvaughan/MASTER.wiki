In this tutorial we delve into some of the more advanced aspects of inheritance tree generation including explicit inheritance relationship specification and time-reversed tree building.  We do this by showing how MASTER can be used to simulate trees under the well-known structured coalescent model.

An extension of Kingman's coalescent, the structured coalescent gives the probability density of phylogenetic trees conditional on the number, location and time of the sampled lineage tips.  Trees can be drawn from this probability distribution via a backward-time continuous time Markov process.

![Coalescence](http://latex.codecogs.com/gif.latex?2L_i%20%5Coverset%7B%5Cchi_i%7D%7B%5Clongrightarrow%7DL_i)

![Migration](http://latex.codecogs.com/gif.latex?L_i%20%5Coverset%7Bm_%7Bij%7D%7D%7B%5Clongrightarrow%7D%20L_j)

# Input file

## Model

## End condition

## Complete input file

# Visualization

[[images/StructuredCoalescentTree_out.png]]