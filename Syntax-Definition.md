All in all it's similar to Java, with these kind of restrictions/modification (of cause we later might relax these restrictions):
#Each class has maximum one constructor
#There are no abstract classes and no interfaces
#Every method can have the additional modifier "unitary", the methods having this modifier can called unitaries and the methods not having the modifier are called procedures. Unitaries can be called instead procedures, but procedures can not be called instead unitaries.
#Every field, argument and local variable, if its type is a primitive and not a class, has to have one of the additional modifiers: "constexpr" or "fridge" ("constexpr" means it is computed at compiletime and "fridge" means it is dealt with at runtime on the quantum computer)
#We have additionally ctrl dagger and ::: (see [[Ctrl And Dagger]])
#We drop all sophisticate Java-features, like generics, exceptions-throwing, serialization, concurrency, ...

To describe the simplified Beyond language we use something similar to the [https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_form BNF notation] where

<code>|</code> means "or", i.e. <code>$1 | $2</code> means that the code can be either <code>$1</code> or <code>$2</code>

<code>{ .. }</code> means repeat mininum 0 times, i.e. <code>{ $1 }</code> means that the code can be <code></code>, <code>$1</code>, <code>$1 $1</code> or <code> $1 $1 $1 </code> or ...

<code>?</code> means 0 times or once, i.e. <code> $1 ? </code> means that the code code can be <code></code> or <code>$1</code>

<code>%%</code> means nothing i.e. <code></code>

<source>
compilation_unit = package_decl { import_decl } { global_decl }
</source>

<source>
package_decl = "package" identifier ';'
</source>

<source>
import_decl = single_import_decl | multi_import_decl
</source>

<source>
single_import_decl = "import" package_name '.' identifier ';'
</source>

<source>
multi_import_decl = "import" package_name '.' '*' ';'
</source>

<source>
global_decl = class_decl | delayed_code 
</source>

<source>
return_type = "void" | type
</source>

<source>
comma_separated_identifiers = %% | identifier | comma_separated_identifiers ',' identifier
</source>

<source>
compile_time_assertion = "compile_time_assert" '(' expression ( ',' string_constant ) ? ')'
</source>

<source>
code_or_not = "code_below" ';' | body
</source>

<source>
method_modifier =      "unitary"
                     | "promised_unitary" (%% | "ctrl" '(' identifier? ')' | "dagger" )
                     | "public"
                     | "protected"
                     | "private"
                     | "static"
</source>

<source>
body = block
</source>

<source>
block = '{'  { statement }  '}'
</source>

<source>
statement = assignment
            | expression ";"
            | block
            | "if" '(' expression ')' statement
            | "if" '(' expression ')' statement "else" statement
            | "while" '(' expression ')' statement
            | "do" statement "while" '(' expression ')' ";"
            | ":::" statement
            | "ctrl" '(' expression ')' statement
            | "dagger" statement
</source>

<source>
assignment = l_value "=" expression ";"
</source>

<source>
expression = l_value
             | constant
             | boolean_expression
             | arithmetical_expression
</source>

<source>
comma_separated_expressions = %% | expression | comma_separated_expressions ',' expression
</source>

<source>
l_value = expression "." identifier
          | expression "." identifier '(' comma_seperated_expressions ')'
          | identifier
          | identifier '[' expression ']'
</source>

<source>
boolean_expression = expression "&&" expression | expression "||" expression | "!" expression
</source>

<source>
arithmetical_expression = "-" expression | expression ("+" | "-" | "*" | "/" | "<" | "<=" | ">" | ">=" | "==" | "!=") expression
</source>

<source>
constant = numerical_constant | boolean_constant | string_constant
</source>

<source>
boolean_constant = "true" | "false"
</source>

