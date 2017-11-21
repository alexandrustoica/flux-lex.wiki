```python
<program> ::= ε | <comment> <program> | <block> <program> | <function> <program>

<block> ::=  <instruction_list> | <comment>  <instruction_list> | <declaration_list> <instruction_list>

<declaration_list> ::=  ε | <declaration_array> | <declaration_variable> | <declaration_struct>
<declaration> ::= <type> <identifier> ";"
<declaration_array> ::= "List" "<" <type> ">" | <declaration_array> "=" "List" "(" atom ")"

<declaration_struct> ::= "type" <identifier> "=" "union" "(" <parameters> ")" ";"
<parameters> ::= ε | <identifier> ":" <type> <parameters>
<type> ::= "Int" | "String"

<function> ::= "def" <identifier> "(" <parameters> ")" "->" <type> "{" <block> <return> "}"
<instruction_list> ::= ε | <instruction> 
<return> ::= "return" <expression>

<expression> ::= <sign_atom> | <separator> <expression> <separator> | 
                 <expression> <operator> <expression> | "(" <expression> ")" 

<sign_atom> ::= <atom> | <operator> <atom> 

<operator> ::= <high_level_operator> | <low_level_operator>
<high_level_operator> ::= "*" | "\" | "%"
<low_level_operator> ::= "-" | "+" | <relation>
<relation> ::= "==" | "!=" | ">=" | "<=" | ">" | "<"  
<atom> ::= <identifier> | <constant>

<instruction> ::= <loop_instruction> | <conditional_instruction> | <assignment> | <function_call>
<assignment> ::= <identifier> "=" <expression>

<conditional_instruction> ::= "if" "(" <condition> ")" "{" <block> "}" | 
      <conditional_instruction> {"else" "if" "(" <condition> ")" "{" <block> "}"} |
      <conditional_instruction> {"else" "{" block"}"}
<condition> ::= <expression> | <expression> <relation> <expression> 

<loop_instruction> ::= "for" "(" <type> <identifier> ":" <interval> ")" "{" <block> "}"
<interval> ::= <identifier> | <range>
<range> ::= "range" "(" "low" ":" <constant> "," "high" ":" <constant> ")"

<function_call> ::= <identifier> "(" <parameters_call> ")" ";"
<parameters_call> ::= ε | <identifier> ":" <atom>

<read> ::= "read" "(" <file_parameter> ")" ";"
<print> ::= "print" "(" <expression> "," <file_parameter> ")" ";"
<file_parameter> ::= ε | "filename" ":" <atom>

<comment> ::= "\\" | <comment> <string> 
```