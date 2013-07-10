The `<leafCountEndCondition>` element(s) can be used to terminate an [[InheritanceTrajectory|InheritanceTrajectory-specification]] or a member of an [[InheritanceEnsemble|InheritanceEnsemble-specification]] when a particular number of leaf (terminal) nodes has been generated.  The element has the following form:

```xml
    <leafCountEndCondition spec='LeafCountEndCondition'
                           nLeaves="INTEGER"
                           includeExtant="BOOLEAN"
                           isRejection="BOOLEAN" />
```

The `nLeaves` attribute specifies the number of terminal nodes at which the simulation will stop.

If the optional `includeExtant` (default "false") is "true", this number includes the number of extant lineages, ensuring the resulting graph has exactly that many leaves following truncation of these lineages.  The default value of "false" is useful because often it is the number of leaves produced as a result of stochastic events which one needs to condition on.  In this case, it may be desirable to apply the [[LineageFilter]] post-processor to remove non-reaction leaves.
