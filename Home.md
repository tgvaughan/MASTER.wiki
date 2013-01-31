This wiki constitutes the primary documentation available for the
MASTER stochastic simulation system, which can be obtained from the
project webpage at http://tgvaughan.github.com/MASTER.

Introduction
============

What is MASTER?
---------------

MASTER (Moments and Stochastic Trees from Event Reactions) is a system
for generating simulated dynamics under a certain type of stochastic
model commonly used to described the dynamics of discrete populations.
These models come under the broad heading of continuous time discrete
state Markovian models.  Specifically, MASTER can simulate the
dynamics of processes which can be described in terms of a particular
kind of birth-death master equation known as the Chemical (or
Combinatoric) Master Equation (CME).  Additionally, trees and networks
can be simulated under the same models.  Simulations are specified in
a human-readable XML syntax and can be performed using a variety of
simulation algorithms.  The results of simulations are stored in
highly portable JSON, Newick and NEXUS formats.

MASTER is an add-on to the [BEAST
2](http://beast2.cs.auckland.ac.nz/index.php/Main_Page) open source
phylogenetic inference package.  For ease of use, however, it is
currently distributed in a stand-alone form.

Should I use MASTER?
--------------------

In deciding whether to use MASTER for a particular problem one should
consider the goals that it sets out to achieve, which are as follows.

1. To be a _versitile_ simulator for the study of continuous time
stochastic population dynamics models and trees/networks
generated. under these models.
2. To enable _easy distribution_ of simulation specifications in an
easy-to-read format.
3. To be _extensible_: it should be possible to add new simulation
algorithms relatively easily.
4. To be _correct_: extensive and ongoing testing allows us to ensure
that the implementation is correct.
5. To be as computationally _efficient_ as possible, but only as far
as the previous goals can still be met.

The question of whether to use MASTER then boils down to a question of
how well the goals above align with your own.  Generally speaking, if
you need to quickly assemble simulations from a variety of different
continuous-time stochastic population dynamics models and want to
retain the ability to easily modify the model structure, you may find
MASTER useful.

On the other hand, if your goal is to perform simulations under a
_single_ model and computational efficiency is the primary concern, it
may instead make sense to produce your own tailored simulator.  Even
in that case, however, MASTER may still prove useful in the initial
exploratory phase.


Installation
============

Instructions for obtaining and installing MASTER are available on the
project webpage at http://tgvaughan.github.com/MASTER.

Usage
=====

MASTER functions by taking a file containing an XML description of a
stochastic model, performing the necessary calculations and writing
the results out to disk in formats depending on the specific type of
simulation requested.  This process is outlined as follows.

[[images/usage.png]]

The following sections introduce in more detail the kinds of models
that MASTER can handle, the nomenclature that is needed to specify
these models within MASTER's framework, and entry points to the full
description of the MASTER input file syntax.

General concepts
----------------

As mentioned above, the models which MASTER deals with are those
stochastic population dynamics models which can be expressed in terms
of the Chemical Master Equation (CME).  The CME in turn determines the
dynamics of a probability distribution over the possible occupancy
 states occupied by a system composed of distinct, internally well-mixed
populations, when those populations are evolving under the influence of
a fixed number of stochastic birth/death processes or "reactions".

The CME itself takes the form

![CME](http://latex.codecogs.com/gif.latex?%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20t%7DP%28%5Cvec%7Bn%7D%2Ct%29%3D%5Csum_k%5Cleft%5BT_k%28%5Cvec%7Bn%7D-%5Cvec%7Bv%7D_k%29P%28%5Cvec%7Bn%7D-%5Cvec%7Bv%7D_k%29%20-%20T_k%28%5Cvec%20n%29P%28%5Cvec%7Bn%7D%2Ct%29%20%5Cright%20%5D)

where
![P(n,t)](http://latex.codecogs.com/gif.latex?%5Cinline%20P%28%5Cvec%7Bn%7D%2Ct%29)
is the probability that the sizes of the populations constituting the
system are equal to the elements of
![n](http://latex.codecogs.com/gif.latex?%5Cvec%7Bn%7D) at time t, and

![T_k(n)](http://latex.codecogs.com/gif.latex?T_k%28%5Cvec%7Bn%7D%29%3D%5Clambda_k%5Cprod_i%5Cfrac%7Bn_%7Bi%2Ck%7D%21%7D%7B%28n_%7Bi%2Ck%7D-q_%7Bi%2Ck%7D%29%21%7D)

is the _propensity_ with which a reaction k occurs.  The variables ![lambda_k](http://latex.codecogs.com/gif.latex?%5Cinline%20%5Clambda_k), ![q_k](http://latex.codecogs.com/gif.latex?%5Cinline%20%5Cvec%7Bq%7D_k) and ![v_k](http://latex.codecogs.com/gif.latex?%5Cinline%20%5Cvec%7Bv%7D_k) are the reaction rate constant, the reactant vector and the reaction state transition vector.  The rate constant fixes the rate at which a reaction contributes to the dynamics *per available reactant permutation*.  The reactant vector specifies the number of individuals contributing to the reaction from each population, and the state transition vector determines the effect that a single reaction event will have on the system state: i.e., ![np=n+v_k](http://latex.codecogs.com/gif.latex?%5Cinline%20%5Cvec%7Bn%7D%27%20%3D%20%5Cvec%7Bn%7D%20&plus;%20%5Cvec%7Bv_k%7D) immediately following a reaction of type k.  Together, these variables completely specify a reaction.  They can be expressed succinctly using the notation of chemical kinetics:

![reaction](http://latex.codecogs.com/gif.latex?%5Csum_i%20q_%7Bi%2Ck%7DX_i%20%5Coverset%7B%5Clambda_k%7D%7B%5Clongrightarrow%7D%5Csum_jp_%7Bj%2Ck%7DX_j)

with the understanding that ![v_k=p_k-q_k](http://latex.codecogs.com/gif.latex?%5Cinline%20%5Cvec%7Bv%7D_k%20%3D%20%5Cvec%7Bp%7D_k%20-%20%5Cvec%7Bq%7D_k).  This basic form is used to describe all stochastic models that MASTER handles, and the first step in performing such a simulation is always the expression of a model in this form.

In addition to a basic understanding of this model framework, it is important that the user also be familiar with the nomenclature MASTER uses to describe populations, reactions and moments.  This is described in the sections below.

### Populations and Population Types

In MASTER, a _population_ refers to a group of indistinguishable
individuals whose state at a particular time is to be recorded as a
single integer specifying the total number of those individuals.  At
the most basic level, this is all you need to know.  However, if
you're ever going to be considering models involving more than a very
small handful of such populations, please continue reading.

Fundamentally, MASTER deals with groups of populations it refers to as
_population types_. Each type is associated with a unique name.  This
name can be any single-word string, but by convention is usually a
single capital letter. Each population type can be associated with an
arbitrary number of actual populations.  These can be thought of as
sub-populations or demes.  MASTER allows these populations to be
arranged in an n-dimensional array.  A population type is completely
specified by both its name and the dimension of the array of
populations it contains.  The featureless (or "scalar") population
referred to in the previous paragraph is simply a population type
containing a single deme.

### Reactions and Reaction Groups

Just as populations are bundled into types, so reactions---the
individual components of the stochastic models we consider---are
brought together into _reaction groups_.  Each reaction group has a
unique name and may contain one or more individual reactions.  The
point of this is to allow large numbers of very similar reactions such
as migrations between individual demes to be logically grouped
together so as to make the model specification more readable.

Just as for populations, it is possible to specify a single named
_reaction_, although internally it is represented by a reaction group
containing only that reaction.


### Moments and Moment Groups

In many instances, the goal of stochastic simulation is not to produce
representative population size histories, but to estimate moments of
the population sizes such as the means, variances and covariances.
Unlike individual trajectories, these are quantities which can be
directly compared with experimental data.

MASTER allows one to estimate the mean and variance of any product of
population sizes.  Sums of these products can also be estimated.  A
single product is referred to as a _moment_.  A collection of these
can be grouped together into a _moment group_. Elements of a group can
be estimated and recorded independently, or summed together.


Input file format
-----------------

This section is the entry point to the wiki pages which describe the details of the XML input format used to specify MASTER simulations.  These pages are primarily intended to serve as a reference, so you shouldn't worry too much about reading them in detail until you've completed reading/working through the tutorials.  That said, it is important to understand the structure of the input file at the coarsest level.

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

The value of the attribute `spec` determines which type of simulation
to run. There are currently 5 distinct simulation types.  While the
overall format of the simulation specification is very similar for
each type, there are differences.  The links below are to pages describing the details of the specification format for each simulation type.

1. [[Trajectory specification]] - single population size simulations
2. [[Ensemble specification]] - multiple population size simulations
3. [[EnsembleSummary specification]] - multiple population size
simulations, with on-the-fly estimation of summary statistics.
4. [[InheritanceTrajectory specification]] - single simulation
including (not limited to) inheritance graph generation
5. [[InheritanceEnsemble specification]] - multiple inheritance graph
simulations


Tutorials
=========

The tutorials below introduce the major features of MASTER.  This should be the starting point for novice users once the software itself has been downloaded and installed, as per the instructions on the [main page](http://tgvaughan.github.com/MASTER).  They are presented in order of increasing complexity, with later tutorials assuming that the user has read through the previous tutorials.

* [[Tutorial 1]]: Simulating dynamics under a stochastic logistic model.
  _(Basic usage and output processing.)_

* [[Tutorial 2]]: Estimating moments from an ensemble of realizations
  of an island migration model.  _(Stochastic moment estimation,
  structured populations, end conditions.)_

* [[Tutorial 3]]: Simulating an infection transmission tree from an
  epidemic model.  (Inheritance graph simulation, inheritance graph
  output.)

* [[Tutorial 4]]: Structured coalescent trees.  (Explicit inheritance
  relationship specification, reverse-time output.)

Acknowledgements
================

<p>Development, both previous and ongoing, of MASTER is only possible due to the generous funding provided by the<br/> <a href="http://www.allanwilsoncentre.ac.nz/">Allan Wilson Centre for Molecular Ecology and Evolution</a>.</p>

<div style="float: right"><img src="images/AWC_logo.png" /></div>

                                          [[images/AWC_logo.png]]
