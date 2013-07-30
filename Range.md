A `<range>` element is used to dictate that a particular [[reaction]] or [[inheritance reaction|reaction-(inheritance)]] should be duplicated for different combinations of the locations of reactants and products.  It takes the following form:

```xml
  <range spec='Range' variableName="STRING" from="INTEGER" to="INTEGER"/>
```

Once included, this element causes `from-to+1` individual reactions to be constructed, with the variable of the chosen name ranging between the chosen bounds.  Any appearance of the variable name in a location string is replaced with the value of the variable for that reaction.  For example, if a reaction string includes the term "X[1,q]" as a reactant or product and if "q" is the name of a range variable with `from="0"` and `to="2"`, three different reactions will be generated with the term becoming each of "X[1,0]", "X[1,1]" and "X[1,2]".

If additional range elements are specified within the same [[reaction]] or [[inheritance reaction|reaction-(inheritance)]] element, variable names of the previous `<range>` elements may be used as bounds for later ones. For example, the following is allowed:
```xml
  <range variableName="i" from="0" to="10"/>
  <range variableName="j" from="0" to="i"/>
```
