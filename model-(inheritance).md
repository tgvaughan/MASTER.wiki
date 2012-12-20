For `InheritanceTrajectory` and `InheritanceEnsemble` simulation types, the `<model>` element has a slightly different form compared with that of the non-inheritance simulation types.  Its general structure is as follows:

    <model spec='InheritanceModel'>
      <!-- One or more <population> or <populationType> elements -->
      <!-- One or more <inheritanceReaction> or <inheritanceReactionGroup> elements -->
    </model>

While the [[population]] and [[populationType]] elements are identical to those in non-inheritance simulation models, the reactions are specified by the modified [[inheritanceReaction]] and [[inheritanceReactionGroup]] elements.  Just as for the standard model element, a model must contain at least one reaction.