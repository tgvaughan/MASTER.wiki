The `<populationType>` element specifies or defines a particular type of population.  It has the following form:

    <populationType spec='PopulationType'
                    typeName="STRING"
                    dim="INTEGER [INTEGER [ ... ] ]" />

The `typeName` attribute specifies a unique name for the population type.  It should start with a letter and contain only letters and numbers (no spaces).  The `dim` attribute specifies the dimensions of the n-dimensional array of populations of this type.  In the case of a structureless population type, use `dim=1` or specify the type implicitly using the [[population]] element.