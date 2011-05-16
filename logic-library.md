The `logic:` library contains primitives for logical operators, looping and branching.

## Logical operators

These primitives are for [Boolean algebra](http://en.wikipedia.org/wiki/Boolean_logic).
They make use of the [xsd:boolean](http://www.w3.org/TR/xmlschema-2/#boolean) datatype, with which there are two possible values: `true` and `false`.
All of these primitives produce values of type `xsd:boolean`, but they consume values of any type:
any argument not explicitly equal to `true` is considered to be equal to `false`. 

### and

This primitive represents the boolean "and" operation.
It expects two arguments at the top of the stack, which are the logical operands.
It pops both arguments from the stack and pushes the boolean value of their logical conjunction.

The inverse of `and` expects a single value at the top of the stack, pops it from the stack and pushes each combination of two values whose conjunction is equal to that value.

Examples:
```java
1)  true true and.

  [1]  true

2)  true false and.

  [1]  false

3)  true 42 and.

  [1]  false

4)  false and~.

  [1]  true false
  [2]  false true
  [3]  false false

5)  true and~.

  [1]  true true
```

### not

This primitive represents boolean negation.
It expects one argument at the top of the stack.
It pops the argument from the stack and pushes the boolean value of its logical complement.

The `not` primitive is its own inverse.

Examples:
```java
1)  false not.

  [1]  true

2)  true not~.

  [1]  false
```

### or

This primitive represents the boolean "or" operation.
It expects two arguments at the top of the stack, which are the logical operands.
It pops both arguments from the stack and pushes the boolean value of their (inclusive) logical disjunction.

The inverse of `or` expects a single value at the top of the stack, pops it from the stack and pushes each combination of two values whose disjunction is equal to that value.

Examples:
```java
1)  true false or.

  [1]  true

2)  true true or.

  [1]  true

3)  false or~.

  [1]  false false
```

### xor

This primitive represents the boolean "exclusive or" operation.
It expects two arguments at the top of the stack, which are the logical operands.
It pops both arguments from the stack and pushes the boolean value of their exclusive logical disjunction.

The inverse of `xor` expects a single value at the top of the stack, pops it from the stack and pushes each combination of two values whose exclusive disjunction is equal to that value.

Examples:
```java
1)  true "foo" xor.

  [1]  true

2)  true true xor.

  [1]  false

3)  true xor~.

  [1]  true false
  [2]  false true
```

## Looping and branching

These primitives control program flow through the use of logical operations.
They are inherited from the Joy programming language and adapted to the streams-of-stacks model.

### branch

This primitive dequotes (executes) one of two programs, depending on a given boolean value.
It expects a stack with three arguments on top: the boolean decision value, the "if true" program **t**, and the "if false" program **f**.
It pops these arguments from the stack, then pushes **p** followed by `op`, where p is the program t if the decision value is equal to `true`, otherwise the program f.

Example:
```java
1)  @list i random-step: i 1 random. 0.5 gt. add sub branch.
2)  0 :random-step.

  [1]  -1
```

### choice

This primitive produces one of two values, depending on a given boolean value.
It is similar to `branch` except that it does not execute the chosen value, but only pushes it to the stack.
It expects a stack with three arguments on top: the boolean decision value, the "if true" value **t**, and the "if false" value **f**.
It pops these arguments from the stack, then pushes t or f, depending on the decision value.

Example:
```java
1)  "this millisecond is " time. 2 mod. 0 equal. "even" "odd" choice. concat.

  [1]  "this millisecond is even"
```

### ifte

This primitive is an "if-then-else" construct which is similar to `branch`, except that instead of expecting a boolean decision value on the stack, it expects a decision program, which is executed to produce a boolean value.
It expects three arguments at the top of the stack: the decision program **d**, the "if true" program **t**, and the "if false" program **f**.
It pops f and t from the stack, then activates (executes) d.
For each resulting stack, it pops the topmost item from the stack, then pushes t if that item is equal to `true`, otherwise f.

Example:
```java
1)  @list p knows: p foaf:knows. \
1)      (foaf:knows. p equal.) (foaf:name. " (mutually)" concat.) foaf:name ifte. \
1)      distinct.
2)
3)  <http://identi.ca/user/114> :knows.

  [1]  "Evan Prodromou (mutually)"
  [2]  "Brian Manley (mutually)"
  [3]  "Dan Brickley (mutually)"
  [...]
  [52]  "Ross Singer"
  [53]  "Jon Phipps"
  [54]  "Gautier Poupeau"
  [...]
```

### while

This primitive executes a program as long as that program produces the value `true`.
It expects two argument at the top of the stack: a decision program **d** and a primary program **p**.
It pops the arguments from the stack, then pushes d back onto the stack and activates (executes) it.
For each resulting stack, it pops the topmost value from the stack.
If that value is not equal to `true`, it produces the stack as-is.
Otherwise, it pushes and activates p, then repeats the process (the next step being to push and activate d).

Example:
```java
1)  # First power of 2 greater than 1000
2)  1000 1 gt (2 mul.) while. popd.

  [1]  1024
```