The `<reaction>` element in an inheritance model has the following form, which is subtly different from that used in a non-inheritance model:

    <reaction spec='InheritanceReaction'
              reactionName='STRING'
              rate='DOUBLE'>
      <!-- Inheritance reaction string -->
    </reaction>

The value of the `<reaction>` element contains an inheritance reaction string, which is almost identical to the non-inheritance reaction string.  The only difference is that the inheritance reaction string allows one to explicitly specify the inheritance relationships between reactant and product individuals.  It takes the form

REACTANT:ID [ + REACTANT:ID [ + ... ] ] -> PRODUCT:ID [ + PRODUCT:ID [ + ... ] ]

where REACTANT and PRODUCT specify individuals from particular populations just as in the non-inheritance reaction string (described [[here|reaction]]).