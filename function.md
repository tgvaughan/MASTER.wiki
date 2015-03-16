The `<function>` element allows users to define named functions that can be
used inside of [[rateMultiplier|Reaction#reaction-rate-multipliers]] and
[[predicate|Reaction#predicates]] expressions.  It has the following structure:

```xml
    <function spec='Function' id="STRING" params="STRING STRING ... STRING">
        <!-- Expression String -->
    </function>
```

The `id` attribute is used to specify a unique name for the function.

The `params` attribute contains a space-delimited list of the parameter names.

The value of the element contains an "expression string", the syntax of which
is described on the [[MASTER expression syntax]] page.

Once such a function is defined, it can be referred by
[[rateMultiplier|Reaction#reaction-rate-multiplier]] and
[[predicate|Reaction#predicates]] expressions.  For instance, the following
defines a function named "myFunc" that returns the length of the hypotenuse of
a right-angled triangle with sides "x" and "y":

```xml
    <function spec='Function' id="myFunc" params="x y">
        sqrt(x^2 + y^2)
    </function>
```

Inside of a [[rateMultiplier|Reaction#reaction-rate-multiplier]] or
[[predicate|Reaction#predicates]] expression, this function can be invoked
using the notation "myFunc(E1,E2)" where E1 and E2 are constants, variables or
any other valid expressions.

Note that functions cannot currently be invoked within function definitions,
either recursively or non-recursively.
