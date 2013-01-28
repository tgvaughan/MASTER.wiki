Like the [[populationEndCondition]], `<lineageEndCondition>` elements specify a system state that, when reached by a simulation trajectory, signals MASTER to terminate the simulation of that trajectory and either discard it entirely (rejection) and restart the calculation, or mark it as finished and move on to the next trajectory (in the case of an ensemble simulation type).  While the [[populationEndCondition]] element specifies an end condition which is met when sums of population sizes reach a particular value, the `<lineageEndCondition>` element specifies end conditions that are met when the number of extant lineages of an inheritance simulation trajectory reach a threshold value.  The element has the following form:

```xml
    <lineageEndCondition spec='LineageEndCondition'
                         nLineages="INTEGER"
                         isRejection="BOOLEAN">
      <!-- Optional <population> element -->
    </lineageEndCondition>
```

The `nLineages` attribute specifies the number of extant lineages that must coexist in the simulation for the end condition to be met.  Note that there is no provision for end conditions being met when the number of lineages is greater or less than this threshold.  The `isRejection` element determines whether meeting this end condition will result in rejection or truncation of the trajectory.

If specified, the optional `<population>` element in the body of `<lineageEndCondtion>` determines that only those lineages currently existing in individuals belonging to that population are included in the end condition check.