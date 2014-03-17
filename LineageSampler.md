This is an [[inheritancePostProcessor]] which truncates all lineages at a particular time, randomly samples from among these new leaves and keeps only sampled leaves and their ancestors.  The element has the following form:

```xml
    <inheritancePostProcessor spec='LineageSampler'
        nSamples="INTEGER"
        samplingTime="DOUBLE"
        reverseTime="BOOLEAN"
        markAnnotation="STRING"
        noClean="BOOLEAN" />
```

The `nSamples` and `samplingTime` attributes are required and specify the number of samples to draw and the time at which the samples are to occur.  Note that if fewer than `nSamples` lineages exist at the chosen time, all available lineages will be chosen.

The optional `reverseTime` attribute (default value "false") specifies the time direction in which the graph is to be read, defining which nodes are ancestral to the others.

The optional `markAnnotation` attribute specifies that the sampled nodes and their ancestors should be annotated with the string provided.  No other change to the graph is made if this attribute is present.

The optional `noClean` attribute (default value "false") determines whether or not LineageSampler will remove/clean singleton nodes that do not represent a state change from the generated tree.
