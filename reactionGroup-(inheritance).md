Just as for non-inheritance models, the inheritance model `<reactionGroup>` element allows a number of inheritance [[reaction|reaction (inheritance)]] elements to be grouped together.  It has the following structure:

```xml
    <reactionGroup spec='InheritanceReactionGroup'
                   reactionGroupName='STRING'
                   rate='DOUBLE'>
      <!-- One or more inheritance <reaction> elements -->
    </reactionGroup>
```

The `reactionGroupName` attribute specifies a unique name for the reaction group.  The name must begin with a letter and contain only letters and numbers (no spaces), and overrides any names set for individual reactions.  The `rate` element specifies the rate that all reactions in the group will have, and also overrides individual reaction settings.