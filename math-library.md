The `math:` library contains primitives for basic arithmetic, trigonometry, random numbers, and so on.

## Arithmetic and basic math

There are two forms of arithmetic in Ripple: integer arithmetic and real-valued arithmetic.
The same primitives are used for each.
For example, the expression `10 3 div.` evaluates to `3` using integer arithmetic (as the operands `10` and `3` are both [xsd:integer](http://www.w3.org/TR/xmlschema-2/#integer) values),
while the mathematically equivalent `10 3e0 div.` evaluates to `3.3333333333333335E0` or similar, depending on the machine,
because `3e0` has the [xsd:double](http://www.w3.org/TR/xmlschema-2/#double) datatype.

...the rule is...

### abs

This primitive finds the absolute value of a number.
It expects a single, numeric argument at the top of the stack.
It pops the argument from the stack and pushes its absolute value.

The inverse of `abs` pops a non-negative value from the stack and pushes each of the value itself and (for positive numbers), the negation of the value.

Examples:
```java
1)  42 abs.

  [1]  42

2)  -100 abs.

  [1]  100

3)  3.1415 abs~.

  [1]  3.1415
  [2]  -3.1415
```

### add

This primitive finds the sum of two numbers.
It expects two arguments at the top of the stack: the operands to the add operation.
It pops the operands from the stack and pushes their sum.

The inverse of `add` is `sub` (see below).

Example:
```java
1)  2 3 add.

  [1]  5

2)  2 3 add~.

  [1]  -1
```

### ceil

This primitive finds the ceiling of a number, i.e. the lowest integer greater than or equal to the number.
It expects a single argument at the top of the stack: the operand.
It pops the operand from the stack and pushes the operand's ceiling value.

This primitive has no special inverse.

Examples:
```java
1)  3.1415 ceil.

  [1]  4

2)  42 ceil.

  [1]  42

3)  -123.45 ceil.

  [1]  -123
```

### div

This primitive finds the quotient of one number divided by another.
It expects two arguments at the top of the stack: the dividend and the divisor.
It pops the operands from the stack and pushes their quotient.
If the divisor is equal to zero, no result is produced.

The inverse of `div` is `mul` (see below).

Examples:
```java
1)  42 6 div.

  [1]  7

2)  1 0 div.

3)  2 3 div~.

  [1]  6
```

### floor

### gt

### lt

### mod

### mul

### neg

### sign

### sub

## Roots and exponentials

### cbrt

### exp

### log

### log10

### pow

### sqrt

## Trigonometry

### acos

### asin

### atan

### cos

### cosh

### sin

### sinh

### tan

### tanh

## Random numbers

### random
