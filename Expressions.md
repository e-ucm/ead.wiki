Expressions allow values to be computed from **variables**, **literals** and sub-* expressions.

A sample expression (pseudocode), which could be used to calculate whether a level is complete or not could be:
```
   ( 100 < ( ( levelScore * 10 ) + ( bonusPoints * 2 ) ) )
```
Here, `100`, `10` and `2` are integer literals; `levelScore` and `bonusPoints` are variables, and each 
parenthesis group, including the outer parenthesis, is an expression. Notice that each expression contains exactly one **operator**.

### Internal syntax

Internally, this is currently stated using a lisp-like, type-prefixed syntax:
```
   ( < i100 ( + ( * i$levelScore i10 ) ( * i$bonusPoints i2 ) ) )
```
although this syntax is strictly for ease of parsing, since once the editor is complete expressions will never need to be edited by hand.

Type-safety is ensured by using prefixes to indicate the type of all literals and variables. The types of expressions depend on their operators, and we explicitly allow certain kinds of type-casts (for example, ` ( + i1 f2.1416 )` is equivalent to `f3.1416` ).

The following prefixes are defined: `i` for integer (eg.: `i123`), `f` for float (eg.: `i3.1416`), `b` for boolean (either `bfalse` or `btrue`), and `s` for string. Strings must be quoted and can contain anything except for unescaped quotes; for instance, `s"printf(\"hello world\");"` is a valid string, but `shello` or `s"hi"there"` are considered syntax errors.

Variables carry a `$` before the name of the variable. Therefore, `i$a` is an integer variable named `a`.




