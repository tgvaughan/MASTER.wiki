The following grammar constitutes a precise description of the annotated tree/network format used in the NEXUS files produced by MASTER.  The grammar is basically [EBNF](http://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_Form) but also has regexp-style character sets such as `[0-9]` and `[a-zA-Z]`.  Quotation marks surround terminals, while unquoted commas represent concatenation.

Note that this grammar allows multiple root nodes, which is important when allowing for the representation of general inheritance graphs.

```
NETWORK ::= ("[&", TYPE, "]")?, NODE, (",", NODE)* ";"

TYPE ::= [RU]

NODE ::= INTERNAL | LEAF
INTERNAL ::= "(", NODE, (",",NODE)*, ")", POST
LEAF ::= POST
POST ::= STRING?, ANNOT?, (":",NUMBER)?

ANNOT ::= "[&", ATTRIB, (",", ATTRIB)* "]"
ATTRIB ::= STRING, "=", VALUE
VALUE ::= NUMBER | STRING | VECTOR
VECTOR ::= "{", (NUMBER | VECTOR), (",", (NUMBER | VECTOR))*, "}"

DIGIT  ::= [0-9]
NUMBER ::= DIGIT+, (".", DIGIT+)?, ([eE]DIGIT+)?
STRING ::= [a-zA-Z0-9|*%/.-+]+
       | "\"", [^"]+, "\""
       | "'", [^']+, "'"
```

All non-matching whitespace is ignored.