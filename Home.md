This wiki constitutes the primary documentation available for the
MASTER stochastic simulation system, which can be obtained from the
project webpage at http://tgvaughan.github.com/MASTER.

Introduction
============

What is MASTER?
---------------

MASTER (Moments and Stochastic Trees from Event Reactions) is a system for generating simulated dynamics under a certain type of stochastic model.  These models come under the broad heading of continuous time discrete state Markovian models.  Specifically, MASTER can simulate the dynamics of processes which can be described in terms of a particular kind of birth-death master equation known as the Chemical (or Combinatoric) Master Equation (CME).  Additionally, trees and networks can be simulated under the same models.  Simulations are specified in a human-readable XML syntax and can be performed using a variety of simulation algorithms.  The results of simulations are stored in highly portable JSON, Newick and NEXUS formats.

MASTER is an add-on to the [BEAST 2](http://beast2.cs.auckland.ac.nz/index.php/Main_Page) open source phylogenetic inference package.  For ease of use, however, it is currently distributed in a stand-alone form. 

Who should use MASTER?
----------------------

General concepts
----------------

Installation
============

Usage overview
==============

Input file format
=================

Tutorials
=========

* [[Tutorial 1]]: Simulating dynamics under stochastic logistic model.  (Basic usage, end conditions, output processing.)

* [[Tutorial 2]]: Estimating moments from an ensemble of realizations of an island migration model.  (Stochastic moment estimation, structured populations.)

* [[Tutorial 3]]: Simulating an infection transmission tree from an epidemic model.  (Inheritance graph simulation, inheritance graph output.)

* [[Tutorial 4]]: Structured coalescent trees.  (Advanced inheritance graphs, reverse-time output.)


