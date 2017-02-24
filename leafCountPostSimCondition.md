This is currently the sole `<postSimCondition>`, and can be used to condition an inheritance simulation
on the number of leaves generated.  If the condition is not met, the simulation is repeated.  This conditioning is done *after* any [[inheritance graph post-processing|inheritancePostProcessor]].  The condition takes the following form:

```xml
    <postSimCondition spec='LeafCountPostSimCondition'
                      nLeaves="INTEGER"
                      exact="BOOLEAN"
                      exceedCondition="BOOLEAN">

        <!-- Zero or more population elements -->

    </postSimCondition>
```

The required `nLeaves` attribute specifies the number of leaf nodes to condition on.

If set to "true", the optional `exact` attribute specifies that the number of leaves must exactly match `nLeaves`.  The default is "false".

If `exact` is "false", the `exceedCondition` attribute specifies whether the condition is greater or equal to ("true") or less than or equal to ("false").  Default is "true".

If one or more [[population]] elements are specified, the condition is placed only on leaves belonging to those populations.

Note that the number of times a simulation is restarted due to failing this condition may be set using the `maxPostSimConditionRejects`
attribute of [[InheritanceTrajectory|InheritanceTrajectory-specification]] or [[InheritanceEnsemble|InheritanceEnsemble-specification]].
