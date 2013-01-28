For `InheritanceTrajectory` and `InheritanceEnsemble` simulation types, the `<model>` element has a subtly different form compared with that of the non-inheritance simulation types.  Its general structure is as follows:

```xml
    <model spec='InheritanceModel'>
      <!-- One or more <population> or <populationType> elements -->
      <!-- One or more inheritance <reaction> or <reactionGroup> elements -->
    </model>
```

While the [[population]] and [[populationType]] elements are identical to those in non-inheritance simulation models, the reactions are specified by the modified [[reaction|reaction (inheritance)]] and [[reactionGroup|reactionGroup (inheritance)]] elements.  Just as for the standard model element, a model must contain at least one reaction.