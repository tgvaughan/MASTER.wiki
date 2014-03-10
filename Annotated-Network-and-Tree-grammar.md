The following grammar constitutes a precise description of the annotated tree/network format used in the NEXUS files produced by MASTER. This format is largely based on the Nexus extensions made by BEAST and accepted by FigTree as described [here](https://code.google.com/p/beast-mcmc/wiki/NexusMetacommentFormat).

In addition, this grammar allows for hybrid nodes as required by the [Extended Newick format](http://dx.doi.org/10.1186/1471-2105-9-532).  Unlike the that specification, however, we explicitly allow for multiple root nodes, which is important for the representation of general inheritance graphs. 

The grammar itself is basically in [EBNF](http://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_Form) but also has regexp-style character sets such as `[0-9]` and `[a-zA-Z]`.  Quotation marks surround terminals, while unquoted commas represent concatenation.

```
NETWORK ::= ("[&", TYPE, "]")?, NODE, (",", NODE)* ";"

TYPE ::= [RU]

NODE ::= INTERNAL | LEAF
INTERNAL ::= "(", NODE, (",",NODE)*, ")", POST
LEAF ::= POST
POST ::= LABEL?, HYBRID?, ANNOT?, (":",NUMBER)?

HYBRID ::= "#", ("H" | "R" | "LGT")?, INTEGER
ANNOT ::= "[&", ATTRIB, (",", ATTRIB)* "]"
ATTRIB ::= STRING, "=", VALUE
VALUE ::= NUMBER | STRING | VECTOR
VECTOR ::= "{", (NUMBER | VECTOR), (",", (NUMBER | VECTOR))*, "}"

DIGIT  ::= [0-9]
INTEGER ::= "0" | [1-9] DIGIT*
NUMBER ::= DIGIT+, (".", DIGIT+)?, ([eE]DIGIT+)?
STRING ::= [a-zA-Z0-9|*%/.-+]+
       | "\"", [^"]+, "\""
       | "'", [^']+, "'"
```

All non-matching whitespace is ignored.