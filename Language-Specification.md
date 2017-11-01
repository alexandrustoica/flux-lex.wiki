## Language Specification 

### Language Definition

###### Code Example

Primitive Types
```
Int integer = 3;
String string = 'Test';
```
Lists
```
List<Int> list = List(2, 3, 4, 5);
```
Struct Definition
```
type Student = union(id: Int, name: String);
```
Struct Usage
```
Student element = Student(id: 1, name: "Test");
```
Assignment  
```
Int sum = left + right;
String result = "Testing " + "the" + " code";
```
Output Stream
```
print(message: "message");
print(message: "message", filename: "file.txt");
```
Input Stream
```
String data = read();
String data = read(filename: test.txt);
```
Conditional
```
if(list.empty()) { print("list empty"); }
else if(!list.none("test")) { print("list contains test"); }
else { print("else"); }	
```
Loops
```
for(Int index: range(low: 2, high: 100) {
	// instructions
}

for(Int element: list) {
	// instructions
}
```
Comments
```
// TODO: Implement function. 
```
Functions
```
def sum(left: Int, right: Int) -> Int {
  return left + right;
}
```
### Alphabet

* upper [A-Z] and lower case letters [a-z] of the English alphabet  
* underline character '_'
* decimal digits [0-9]

### Lexical

1. Special Symbols

| Name           | Symbols                                  |
| :------------- | :--------------------------------------- |
| operators      | + - * / % = > < <= == >= -> != !         |
| separators     | (  ) [  ] {  }  :  ;  \space  \tab \n // /* */ |
| reserved_words | List, String, Int, type, union, print, read, if, for, range, def, else, return |

2. Identifier

```
identifier = (letter | "_") {(letter | digit | "_")}
digit = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
not_zero_digit =  "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
letter = "A" | ... | "Z" | "a" | ... | "z"
```

3. Constants

```
constant = integer | string
integer = "0" | (["-"] | ["+"]) not_zero_digit {digit}
char = letter | digit | special_symbols
string = char {char}
```

### Syntax

1.  Rules 

```
program = {comment} block {function}
```
```
block = {comment} {declaration_list} instruction_list
```
```
declaration_list = {declaration_array} | {declaration_variable} | {declaration_struct}
```
```
declaration = type identifier ";"
```
```
declaration_array = "List" "<" type ">" {("=" "List" "(" atom ")")}
```
```
declaration_struct = "type" identifier "=" "union" "(" {identifier ":" type} ")" ";"
```
```
type = "Int" | "String"
```
```
function = "def" + identifier "(" {identifier ":" type} ")" "->" 
						type "{" block return expression "}"
```
```
instruction_list = {instruction}
```
```
return = "return" expression
```
```
expression = (atom | { operator atom }) | separator expression separator) ";"
```
```
expression = (atom | atom operator expression | "(" expression ")" ) ";"
```
```
operator = high_level_operator | low_level_operator
```
```
high_level_operator = "*" | "\" | "%"
```
```
low_level_operator = "-" | "+" | relation
```
```
atom = identifier | constant
```
```
instruction = loop_instruction | conditional_instruction | assigment |
												function_call
```
```
assigment = identifier "=" expression
```
```
conditional_instruction = "if" "(" condition ")" "{" block "}"
	{"else" "if" "(" condition ")" "{" block "}"}
	{"else" "{" block"}"}
```
```
condition = expression | ( expression relation expression )
```
```
relation = "==" | "!=" | ">=" | "<=" | ">" | "<"  
```
```
loop_instruction = "for" "(" type identifier ":" (identifier | range) ")"
	"{" block "}"
```
```
function_call = identifier "(" { identifier ":" (identifier | constant) } ")" ";"
```
```
read = "read" "(" {"filename" ":" atom} ")" ";"
```
```
print = "print" "(" ({expession} | 
	{expession} ","	{"filename" ":" atom}) ")" ";"
```
```
range = "range" "(" "low" ":" constant "," "high" ":" constant ")"
```
```
comment = "\\" {string} 
```

![>](https://i.imgur.com/yDPWqFS.png)

| Key | Codification | 
|:--|--:|
|identifier   | 00 |
|constant     | 01 |
|Int          | 02 |
|String       | 03 |
|List         | 04 |
|type         | 05 |
|union        | 06 |
|print        | 07 |
|read         | 08 | 
|if           | 09 |
|else         | 10 |
|for          | 11 |
|range        | 12 |
|def          | 13 |
|return       | 14 |
|—>           | 15 |
|+            | 16 |
|-            | 17 | 
|/            | 18 |
|*            | 19 |
|;            | 20 |
|:            | 21 |
|=            | 22 |
|==           | 23 |
|!=           | 24 |
|!            | 25 |
|>=           | 26 |
|<=           | 27 |
|<            | 28 |
|>            | 29 |
|(            | 30 |
|)            | 31 |
|,            | 32 |
|"            | 33 |
|’            | 34 |
|//           | 35 |
|}            | 36 |
|{            | 37 |

```
REGEX_RELATION = "!=|==|>=|<=|<|>"
REGEX_IDENTIFIER = "\\b(_|[a-z]|[A-Z])((_|[a-z]|[A-Z]|\\d){0,249})\\b"
REGEX_CONST_STRING = "\"[^\"]+\""
REGEX_SPECIAL_OPERATORS = "->"
REGEX_MATH_OPERATORS = "\\+|-|/|\\*|%"
REGEX_SEPARATORS = "[ (){}:;\",\\t]"
REGEX_ATTRIBUTION = "="
REGEX_OPERATORS = "$REGEX_SPECIAL_OPERATORS|$REGEX_RELATION|$REGEX_MATH_OPERATORS"
REGEX_NUMBERS = "\\d+"
REGEX_TOKENS = "$REGEX_CONST_STRING|(\\w+)|$REGEX_OPERATORS|$REGEX_ATTRIBUTION|$REGEX_SEPARATORS|$REGEX_NUMBERS"
```

### Algorithm

1. The lexical analyzer reads from the file source the data as list of strings. (a list for each line) 
2. The lexical analyzer uses a Finder in order to find all the tokens from the string / line (that respect the REGEX_TOKEN).
3. The lexical analyzer takes each token from the line and tries to find the token's type (identifier, keyword, constant etc).
4. The lexical analyzer saves the token in the internal form of the program (and in the table of symbols if the token is identifier or const).
5. If the lexical analyzer finds an error (identifier with wrong name format, open quotes, etc), the analyzer will save it to an accumulator of errors using it's own ***validator*** object.