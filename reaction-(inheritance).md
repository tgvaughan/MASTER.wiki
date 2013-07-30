The `<reaction>` element in an inheritance model has the following form, which is subtly different from that used in a non-inheritance model:

```xml
    <reaction spec='InheritanceReaction'
              reactionName='STRING'
              rate='DOUBLE'>
      <!-- Inheritance reaction string -->
      <!-- Optional range elements -->
    </reaction>
```

The value of the `<reaction>` element contains an inheritance reaction string, which is almost identical to the non-inheritance reaction string.  The only difference is that the inheritance reaction string allows one to explicitly specify the inheritance relationships between reactant and product individuals.  It takes the form

REACTANT:ID [ + REACTANT:ID [ + ... ] ] -> PRODUCT:ID [ + PRODUCT:ID [ + ... ] ]

where REACTANT and PRODUCT specify individuals from particular populations just as in the non-inheritance reaction string (described [[here|reaction]]).  The only difference is the addition of the `:ID` tags to each individual specifier.  Each `ID` must be a positive integer and has the following effect: all products associated with each unique ID on the right-hand-side of the reaction are considered direct descendents of all of the reactants having that same ID on the left-hand side of the reaction.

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

Finally, one or more optional [[range]] elements can be included within <reaction> to specify multiple reactions between individuals in different locations. This can dramatically simplify the specification of complex reaction networks.