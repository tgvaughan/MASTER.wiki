The following grammar constitutes a precise description of the annotated tree/network format used in the NEXUS files produced by MASTER. This format is largely based on the use of the [Nexus meta-comment format](https://code.google.com/p/beast-mcmc/wiki/NexusMetacommentFormat) used by BEAST and FigTree.

In addition, this grammar allows for hybrid nodes as required by the [Extended Newick format](http://dx.doi.org/10.1186/1471-2105-9-532).  Unlike the that specification, however, we explicitly allow for multiple root nodes, which is important for the representation of general inheritance graphs. 

The grammar itself is basically in [EBNF](http://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_Form) but also has regexp-style character sets such as `[0-9]` and `[a-zA-Z]`.  Quotation marks surround terminals, while unquoted commas represent concatenation.

```
NETWORK ::= ("[&", TYPE, "]")?, (NODE, (",", NODE)*)? ";"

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

Note that this grammar allows for trees with no nodes.  This is not an accident.  Occasionally a selected post-processing algorithm will remove all of the nodes in a tree.  This can happen, for instance, if the model involves a "sampling" reaction that by chance happens not to fire in a particular simulation.  Filtering out all unsampled leaves and internal nodes not ancestral to sampled leaves will then remove all nodes.  This result a perfectly valid conditioned simulation result, and must be representable in the output format.