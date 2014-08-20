The `<reaction>` element is defined in the following way:

```xml
    <reaction spec='Reaction' reactionName='STRING' rate='RATESPEC'>
      <!-- Reaction String -->
      <!-- Optional range elements -->
    </reaction>
```

The optional `reactionName` attribute can be used to specify a unique identifying name of the reaction.  

The `rate` attribute specifies one or more rates at which the reaction will occur, per individual reactant configuration.  (If a reaction requiring two individual members of a population of size 10 has a rate of 0.1, the overall _propensity_ of that reaction will be 0.1*10*(10-1)=9 per unit time.) The value of this attribute is a RATESPEC which may either be a single double-precision number, or a comma-delimited list of RATE:TIME pairs:

RATE1:TIME1, RATE2:TIME2, RATE3:TIME3, ...

where RATE1 is the rate between times TIME1 and TIME2, RATE2 applies between TIME2 and TIME3 and so-on. The rate is assumed to be zero for the period between time zero (the start of the simulation) and TIME1.  Additionally, one can omit :TIME1 in which case RATE1 is assumed to apply at time zero.

The value of the element contains the "reaction string" which is a human-readable description of the reactant and product individuals involved in the reaction. It is an ASCII representation of a simple chemical reaction, and takes the form

    REACTANT [ + REACTANT [ + ... ] ] -> PRODUCT [ + PRODUCT [ + ... ] ]

where REACTANT and PRODUCT specify individuals involved in the reaction.  For the sake of the kinds of birth-death processes we deal with here, only the population that these individuals belongs to matters.  This is specified using the following format:

    TYPE[loc]

where TYPE is the unique name given to the population type and `[loc]` is the specific location of the population within that type, given as a list of integers.  For example, in the case of a population type named "X" defined using the attribute `dim="2 2"` a sensible REACTANT or PRODUCT would be "X[1,0]".

In the case that the population type has only a single population, the square brackets can be omitted.  Also, if two or more members of a population exists on the same side of the `->`, they can be collapsed together by prefixing the population type name with an integer representing the number of times that the individual occurs.  Finally, if no individuals are present on one side of the `->`, the place-holder `0` must be used there instead.  For example, a linear decay process could be represented by the reaction `X -> 0`.

One or more optional [[iteration]] elements can be included within `<reaction>` to specify multiple reactions between individuals in different locations.  This can dramatically simplify the specification of complex reaction networks.

### Inheritance-specific considerations

For [[InheritanceTrajectory|InheritanceTrajectory specification]] or [[InheritanceEnsemble|InheritanceEnsemble specification]] simulations, there is some additional complexity due to the fact that inheritance relationships between reactants and products need to be specified.  To do this, we use the following augmented form of the reaction specification string:

REACTANT:ID [ + REACTANT:ID [ + ... ] ] -> PRODUCT:ID [ + PRODUCT:ID [ + ... ] ]

Each `ID` must be a positive integer and has the following effect: all products associated with each unique ID on the right-hand-side of the reaction are considered direct descendents of all of the reactants having that same ID on the left-hand side of the reaction.

The following two reaction strings, which correspond to the same process `2X -> X` under population-only simulation types, generate very distinct modifications to an inheritance tree.  Firstly

    X:1 + X:2 -> X:1

results in a continuation of the lineage belonging to the first reactant individual and a termination of the lineage belonging to the second.  Alternatively,

    X:1 + X:1 -> X:1

results in a joining of the two lineages belonging to the reactants.

If the `:ID`s are omitted from the individual specifiers, the following "greedy" algorithm is used to assign children to parents:

1. Select the first reactant individual, naming it R.
2. Assign all product individuals having the same population type as R to be children of R.
3. If unprocessed reactants remain, set R to be the next reactant and go back to 2.
4. End.

If included, the `:ID`s have no effect on non-inheritance simulations.
