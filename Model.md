The `<model>` element specifies the birth-death model that MASTER will simulate.  It has the following basic structure:

    <model spec='Model'>
      <!-- Populations and/or Population Types -->
      <!-- Reaction Groups and/or Reactions -->
    </model>

Firstly, the model consists of elements defining the population types constituting the system state.  These can be specified directly via one or more [[PopulationType]] elements, or specified using the type corresponding to a particular [[Population]] element.  The second approach makes specification easier when the population is unstructured.

Secondly, the model consists of elements defining the reactions under which the system state will evolve.  These reactions may be grouped into logical [[ReactionGroup]] elements, or specified individually using [[Reaction]] elements.