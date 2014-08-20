The `<iteration>` element is used to indicate that the given reaction string in the parent `<reaction>` element actually represents multiple reactions in the model.  It takes the following form

```xml
   <iteration spec='Iteration'>
      <!--- One or more Range elements --->
   </iteration>
```

Each `<iteration>` element contains one or more [[range|Range]] elements.