The `stack:` library contains stack- and list-oriented primitives inherited from the [Joy](http://en.wikipedia.org/wiki/Joy_(programming_language) programming language,
as well as primitives dealing with the application of mappings.

## Application primitives

Some of these primitives (i.e. `dip`, `dipd`, `fold`, and `map`) are inherited from Joy, having been adapted to Ripple semantics.
The `apply` primitive is roughly equivalent to Joy's `i` combinator, while the remaining primitives support POSIX-style regular expressions.

### apply

This is the simplest primitive which applies mapping semantics.
All of the other primitives in this section, apart from `ary`, are variations on `apply`.
It expects one argument at the top of the stack, which is interpreted as a program to be executed.
Depending on the type of the argument, it is executed in different, conceptually equivalent ways:

* if it is a list, it is dequoted.  E.g. `(1 2 3)` becomes `1 2 3`.
* if it is a primitive, it is applied to the rest of the stack according to the internal rules of the primitive
* if it is a URI, it is treated as an RDF predicate, and solutions are derived from RDF statements
* if it is a string, it is treated as a "key", and solutions are derived from key/value pairs

Other, internal types have their own semantics, while some types have no defined semantics.

This primitive pops its argument from the stack, then determines what type of mapping it represents, as in the list above.
If it is has no other semantics, it becomes a null mapping (which simply produces no solutions).
Using the well-defined **arity** of the mapping, Ripple reduces the remainder of the stack until there are a corresponding number of **inactive** items at the top of the stack.
These are then popped from the stack and passed into the mapping as its arguments,
and the resulting solutions are then produced.

Note that the expression `apply.` or `apply op` has the same solution space as the expression `.` or `op`; the difference is that `apply` can be used as an inactive element in programs (i.e. delaying evaluation), whereas `op` forces evaluation wherever it appears.  The `apply` primitive may also be used to make an application step more obvious than an extra `.`.

Examples:
```java
1)  (1 2 3) apply.

  [1]  1 2 3

2)  42 dup apply.

  [1]  42 42

3)  <http://identi.ca/user/114> foaf:knows apply.

  [1]  <http://identi.ca/user/1>
  [2]  <http://identi.ca/user/58>
  [3]  <http://identi.ca/user/58>
  [...]

4)  <http://identi.ca/user/114> (foaf:name bio:olb) each. apply.

  [1]  "Danny Ayers"
  [2]  "semweb fan, works for  Talis"
```

### ary

This primitive forces evaluation of the stack to a given depth.
Essentially, it applies an identity mapping with a given arity.
For example, the program `-2 abs. 3` is fully reduced, according to Ripple's default lazy evaluation, in which solutions are required only to have an inactive item (such as `3` and unlike the application operator represented by `.`) at the top of the stack.
It does not matter that the stack can be further simplified by applying the `abs` primitive; until some mapping requires the item below `3` in the stack, it will not be computed.
However, the expression `-2 abs. 3 add.` will force `abs` to be applied, because `add` requires two arguments.
This is the action of the `ary` primitive, which has no other effect on the stack.
It expects a single argument on the top of the stack, which is the arity of the identity mapping to be applied.
It causes the stack to be reduced to so many levels, and produces the resulting stacks as solutions.

This primitive is often used in recursive functions, and at the command line when it is a **human** who needs to see items further down in the stack.

Examples:
```java
1)  -2 abs. 3 2 ary.

  [1]  2 3

2)  # Without the "ary", this would never terminate
3)  @list each: rdf:first (rdf:rest. :each.) both. 2 ary. apply.
3)  
4)  (1 2 3) :each.

  [1]  3
  [2]  2
  [3]  1
```

### dip

This primitive is inherited from Joy, and applies the mapping **immediately below** the topmost item on the stack.
It expects two arguments on the top of the stack.
It pops the arguments from the stack, retains the first argument (the second-to-topmost item on the stack) and applies the mapping associated with the second argument to the rest of the stack.
It then pushes the first argument onto each solution.

This primitive is often used in combination with `ary` (see above), in order to force the application of the mapping, which would otherwise not be applied for an end solution as it's not at the top of the stack.

Examples:
```java
1)   1 2 dup dip.

  [1]  1 dup. 2

2)   1 2 dup dip. 2 ary.

  [1]  1 1 2
```

### dipd

This primitive behaves identically to `dip` (see above), except that it expects **three** arguments (of which the mapping to be applied is the top-most) and places the mapping **two** levels deep into the stack.

Examples:
```java
1)  1 2 3 dup dip.

  [1]  1 2 dup. 3

2)  1 2 3 dup dip. 2 ary.

  [1]  1 2 2 3
```

### fold

This primitive aggregates a list by applying a mapping sequentially to the items in the list.
For example, it can be used to find the sum of the numbers in a list, or to execute a domain-specific program in sequence.
It expects three arguments at the top of the stack: the list to fold, an initial value which serves as a "starting point" for the fold, and a mapping which generally consumes two arguments and produces one item at the top of the stack.
It pops the arguments from the stack, then pushes the initial value and the first element in the list back to the stack.
For each item in the list, it pushes the item to the stack, then applies the mapping.
Each time the mapping is applied, it leaves a new item at the top of the stack, which serves as the initial value for the next application of the mapping.

Examples:
```java
1)  (1 2 3) 0 add fold.

  [1]  6

2)  (1 2 3) 100 add fold.

  [1]  106

3)  () 42 add fold.

  [1]  42

4)  @list l invert:  l () swons fold.
5)  (1 2 3) :invert.

  [1]  (3 2 1)

6)  @list v mappings preserve-path:  mappings v (dupd. apply.) fold.
7)  <http://identi.ca/user/114> (foaf:knows foaf:name) :preserve-path. distinct.          

  [1]  <http://identi.ca/user/114> <http://identi.ca/user/58> "kael"
  [2]  <http://identi.ca/user/114> <http://identi.ca/user/1> "Evan Prodromou"
  [3]  <http://identi.ca/user/114> <http://identi.ca/user/226> "Dan Brickley"
  [...]
```

### map

This primitive applies a mapping to a list in an entry-wise fashion, producing a new list.
It expects two arguments at the top of the stack: a list and a mapping.
It pops the arguments from the stack, then pushes a new list which constructed by applying the mapping in turn to each item in the original list.

Examples:
```java
1)  (1 2 3) neg map.

  [1]  (-1 -2 -3)

2)  (0 1 2) sqrt map.

  [1]  (0.0E0 1.0E0 1.4142135623730951E0)
  [2]  (0.0E0 -1.0E0 1.4142135623730951E0)
  [3]  (0.0E0 1.0E0 -1.4142135623730951E0)
  [4]  (0.0E0 -1.0E0 -1.4142135623730951E0)
```

### option-apply

This primitive applies a mapping "zero or one" times.
It is used in connection with the `?` construct in Ripple's regular expression syntax.
It expects one argument on the top of the stack: a mapping.
It pops the mapping from the stack and pushes a wrapper for the mapping which has the following behavior.
When applied, the wrapper produces the remaining stack as a solution.
In parallel, it applies the mapping and produces any solutions.

Examples:
```java
1)  1 (10 add.) option-apply. apply.

  [1]  1
  [2]  11

2)  1 (10 add.)?               

  [1]  1
  [2]  11

3)  <http://identi.ca/user/114> foaf:name.            

  [1]  "Danny Ayers"

4)  <http://identi.ca/user/114> foaf:knows? foaf:name.

  [1]  "Danny Ayers"
  [2]  "Jim Hughes"
  [3]  "Evan Prodromou"
  [4]  "Brian Manley"
```

### plus-apply

This primitive applies a mapping "one or more" times.
It is used in connection with the `+` construct in Ripple's regular expression syntax.
It expects one argument on the top of the stack: a mapping.
It pops the mapping from the stack and pushes a wrapper for the mapping which, when applied, generates intermediate solutions as follows.
The original stack is considered to be an intermediate solution of order 0.
When the mapping is applied to intermediate solutions of order 0, the resulting intermediate solutions are of order 1, and so on.
The `plus-apply` wrapper produces intermediate solutions of order 1 and higher as end solutions.

Examples:
```java
1)  (1 2 3) rdf:rest plus-apply. apply.  rdf:first.

  [1]  2
  [2]  3

2)  (1 2 3) rdf:rest+ rdf:first.              

  [1]  2
  [2]  3

3)  <http://identi.ca/user/114> foaf:knows+

  [1]  <http://identi.ca/user/1>
  [3]  <http://identi.ca/user/58>
  [4]  <http://identi.ca/user/226>
```

### range-apply

This primitive applies a mapping "from n to m" times.
It is used in connection with the `{n, m}` construct in Ripple's regular expression syntax.
It expects three argument on the top of the stack: a mapping, a "min" value **n**, and a "max" value **m**, where m >= n.
It pops the arguments from the stack and pushes a wrapper for the mapping which, when applied, generates intermediate solutions as follows.
The original stack is considered to be an intermediate solution of order 0.
When the mapping is applied to intermediate solutions of order 0, the resulting intermediate solutions are of order 1, and so on.
The `range-apply` wrapper produces intermediate solutions of order n through m (inclusive) as end solutions.

Examples:
```java
1)  (1 2 3 4 5) rdf:rest 1 3 range-apply. apply.

  [1]  (2 3 4 5)
  [2]  (3 4 5)
  [3]  (4 5)

2)  (1 2 3 4 5) rdf:rest{1, 3}             

  [1]  (2 3 4 5)
  [2]  (3 4 5)
  [3]  (4 5)
```

### star-apply

This primitive applies a mapping "zero or more" times.
It is used in connection with the `*` construct in Ripple's regular expression syntax.
It expects one argument on the top of the stack: a mapping.
It pops the mapping from the stack and pushes a wrapper for the mapping which, when applied, generates intermediate solutions as follows.
The original stack is considered to be an intermediate solution of order 0.
When the mapping is applied to intermediate solutions of order 0, the resulting intermediate solutions are of order 1, and so on.
The `star-apply` wrapper produces intermediate solutions of order 0 and higher (i.e. all intermediate solutions of any order) as end solutions.

Examples:
```java
1)  (1 2 3) rdf:rest star-apply. apply.

  [1]  (1 2 3)
  [2]  (2 3)
  [3]  (3)
  [4]  ()

2)  (1 2 3) rdf:rest*             

  [1]  (1 2 3)
  [2]  (2 3)
  [3]  (3)
  [4]  ()
```

### times-apply

This primitive applies a mapping "n" times.
It is used in connection with the `{n}` construct in Ripple's regular expression syntax.
It expects two argument on the top of the stack: a mapping and a value **n**.
It pops the arguments from the stack and pushes a wrapper for the mapping which, when applied, generates intermediate solutions as follows.
The original stack is considered to be an intermediate solution of order 0.
When the mapping is applied to intermediate solutions of order 0, the resulting intermediate solutions are of order 1, and so on.
The `times-apply` wrapper produces intermediate solutions of order n as end solutions.

Examples:
```java
1)  (1 2 3 4 5) rdf:rest 3 times-apply. apply. 

  [1]  (4 5)

2)  (1 2 3 4 5) rdf:rest{3}                   

  [1]  (4 5)
```

## List operations

Most of the stack and list primitives in Ripple are borrowed from Joy, although their semantics in some cases has been extended to fit Ripple's multiple-valued style of evaluation.
Since lists are equivalent to programs in Ripple, any "list" argument to one of these primitives may just as well be any program (even an atomic program such as another primitive).
Where the operation calls for dequoting a list, the program is executed instead.

### at

This primitive finds the item at a specified position in a list.
It expects two arguments at the top of the stack: a list and an integer index **i**.
It pops the arguments from the stack, then pushes the item at index i in the list (where lists are 1-indexed), provided that the index is in range.

Examples:
```java
1)  ("a" "b" "c" "d") 2 at.

  [1]  "b"
```

### cat

This primitive concatenates two lists.
It expects two arguments at the top of the stack, both lists.
It pops the lists from the stack, concatenates them, and pushes the result to the stack.

Examples:
```java
1)  (42) () cat.

  [1]  (42)

2)  (1 2) (3 4) cat.

  [1]  (1 2 3 4)

3)  (1 (2 3)) apply cat..

  [1]  1 2 3
```

### cons

This primitive adds an item to a list.
It expects two arguments at the top of the stack: an item and a list.
It pops the arguments from the stack, then prepends the item to the list and pushes the result.

Examples:
```java
1)  42 () cons.

  [1]  (42)

2)  42 (1 2 3) cons.

  [1]  (42 1 2 3)

3)  42 dup cons..

  [1]  42 42
```

### drop

This primitive removes the first n items from a list.
It expects two arguments at the top of the stack: a list and the number **n**.
It pops the arguments from the stack, then removes the first n items from the list and pushes it onto the stack.

Examples:
```java
1)  ("a" "b" "c" "d") 2 drop.

  [1]  ("c" "d")

2)  ("a" "b" "c" "d") 4 drop.

  [1]  ()
```

### empty

This primitive checks whether a list is empty.
It expects a single argument at the top of the stack: a list or an item which can be coerced to a list.
It pops the list from the stack, then pushes `true` if the list is empty, otherwise false.

Examples:
```java
1)  (1 2 3) empty.

  [1]  false

2)  rdf:nil empty.

  [1]  true
```

### has

This primitive searches tests for the presence of an item in a list.
It expects two arguments at the top of the stack: a list and an item to search for.
It pops the arguments from the stack, then pushes `true` if an item equal (according to Ripple's natural order) to the specified item is present in the list, otherwise `false`.

Examples:
```java
1)  (1 2 3) 2 has.

  [1]  true

2)  (1 2 3) 4 has.

  [1]  false
```

### in

This primitive checks for the presence of an item in a list, like `has` (see above), the only difference being the order of arguments.
It expects two arguments at the top of the stack: an item to search for, and a list.
It pops the arguments from the stack, then pushes `true` if an item equal (according to Ripple's natural order) to the specified item is present in the list, otherwise `false`.

Examples:
```java
1)  2 (1 2 3) in.

  [1]  true

2)  4 (1 2 3) in.

  [1]  false
```

### max

This primitive finds the maximum item in a list according to Ripple's natural order.
It expects a single argument at the top of the stack: a list.
It pops the argument off of the stack, then pushes the maximum item in the list to the stack.

Examples:
```java
1)  (1 4 6 4 1) max.

  [1]  6
```

### min

This primitive finds the minimum item in a list according to Ripple's natural order.
It expects a single argument at the top of the stack: a list.
It pops the argument off of the stack, then pushes the minimum item in the list to the stack.

Examples:
```java
1)  (1 3 1) min.

  [1]  1
```

### of

This primitive finds the item at a specified position in a list, like `at` (see above), the only difference being the order of arguments.
It expects two arguments at the top of the stack: an integer index **i** and a list.
It pops the arguments from the stack, then pushes the item at index i in the list (where lists are 1-indexed), provided that the index is in range.

Examples:
```java
1)  3 ("a" "b" "c" "d") of.

  [1]  "c"
```

### size

This primitive finds the size, or length of a list.
It expects a single argument on top of the stack: a list.
It pops the list from the stack, then pushes the size of the list.

Example:
```java
1)  (1 2 3) size.

  [1]  3

2)  () size.

  [1]  0

3)  rdf:nil size.

  [1]  0
```

### take

This primitive takes and retains the first n items in a list.
It is complementary to `drop` (see above).
It expects two arguments at the top of the stack: a list and a number **n**.
It pops the arguments from the stack, then finds the first n elements in the list, pushing the resulting list to the stack.

Example:
```java
1)  ("a" "b" "c" "d") 3 take.

  [1]  ("a" "b" "c")

2)  (1 2 3) dup. 2 take. swap. 2 drop. cat.

  [1]  (1 2 3)
```

### uncons

This item separates a list from its first item.
It is complementary to `cons` (see above).
It expects a single argument at the top of the stack: a list.
It pops the list from the stack, removes the first item from the list and pushes it to the stack, then pushes the remainder of the list.

Example:
```java
1)  (1 2 3) uncons.

  [1]  1 (2 3)

2)  (1 2 3) uncons. cons.

  [1]  (1 2 3)
```

## Stack shufflers

These primitives permute the order of items on the stack, and/or remove items from the stack.

### dup

This primitive duplicates an item.
It expects one argument at the top of the stack.
It pops the argument from the stack, then pushes two references to the object onto the stack.

Examples:
```java
1)  "foo" dup.

  [1]  "foo" "foo"

2)  10 dup. mul.

  [1]  100
```

### dupd

This primitive duplicates an item immediately below the topmost item on the stack.
It expects two arguments at the top of the stack: the item to be duplicated, and any other item.
It pops both arguments from the stack, then pushes two references to the item of interest, then pushes the other item.

Example:
```java
1)  1 2 dupd.

  [1]  1 1 2
```

### pop

This primitive pops the topmost item from the stack and yields the remaining stack as a solution.

Example:
```java
1)  1 2 3 pop.

  [1]  1 2
```

### popd

This primitive removes the second-to-topmost item from the stack.
It expects a stack with two arguments: the item to be removed, and a don't-care item.
It pops both arguments from the stack, then pushes the don't care item back to the stack.

Example:
```java
1)  1 2 3 popd.

  [1]  1 3
```

### rolldown

This primitive permutes the order of the top three items on the stack, shifting them down and carrying the deepest item up to the top of the stack.
It expects a stack with three arguments **i1**, **i2**, and **i3**.
It pops the arguments from the stack, then replaces them in the order i2, i3, i1.

Example:
```java
1)  1 2 3 4 rolldown.

  [1]  1 3 4 2
```

### rolldownd

This primitive permutes the order of the three items below the topmost item on the stack, shifting them down and carrying the deepest item up to the second-to-top position in the stack.
It expects a stack with four arguments **i1**, **i2**, **i3**, and **i4**.
It pops the arguments from the stack, then replaces them in the order i2, i3, i1, i4.

Example:
```java
1)  1 2 3 4 rolldownd.

  [1]  2 3 1 4
```

### rollup

This primitive permutes the order of the top three items on the stack, shifting them up and moving the topmost item down below the other two.
It expects a stack with three arguments **i1**, **i2**, and **i3**.
It pops the arguments from the stack, then replaces them in the order i3, i1, i2.

Example:
```java
1)  1 2 3 4 rollup.

  [1]  1 4 2 3
```

### rollupd

This primitive permutes the order of the three items below the topmost item on the stack, shifting them up and moving the second-to-top item on the stack down beneath the other two.
It expects a stack with four arguments **i1**, **i2**, **i3**, and **i4**.
It pops the arguments from the stack, then replaces them in the order i3, i1, i2, i4.

Example:
```java
1)  1 2 3 4 rollupd.

  [1]  3 1 2 4
```

### rotate

This primitive permutes the order of the top three items on the stack, swapping the first and third items.
It expects a stack with three arguments **i1**, **i2**, and **i3**.
It pops the arguments from the stack, then replaces them in the order i3, i2, i1.

Example:
```java
1)  1 2 3 4 rotate.

  [1]  1 4 3 2
```

### rotated

This primitive permutes the order of the three items beneath the top-most item on the stack, swapping the first and third items.
It expects a stack with four arguments **i1**, **i2**, **i3**, and **i4**.
It pops the arguments from the stack, then replaces them in the order i3, i2, i1, i4.

Example:
```java
1)  1 2 3 4 rotated.

  [1]  3 2 1 4
```

### self

This primitive is the identity mapping, transmitting a stack unaltered.
It takes any stack and produces the same stack as a solution.

This primitive is its own inverse.

Example:
```java
1)  1 2 3 self.

  [1]  1 2 3
```

### swap

This item swaps the two items at the top of a stack.
It expects two arguments at the top of the stack, which it pops off and pushes back in the opposite order.

Example:
```java
1)  "a" "b" "c" swap.

  [1]  "a" "c" "b"
```

### swapd

This item swaps the two items immediately beneath the top of a stack.
It expects three arguments at the top of the stack.
It pops the topmost item from the stack, then pops the other two items and pushes them back in the opposite order.
Finally, it restores the original topmost item to the stack.

Example:
```java
1)  "a" "b" "c" swapd.

  [1]  "b" "a" "c"
```

## Mixed list/stack operations

These are convenience primitives.

### swons

This primitive has the effect of a `swap` operation followed by a `cons` operation.

Example:
```java
1)  (1 2 3) 42 swons.

  [1]  (42 1 2 3)
```

### unswons

This primitive has the effect of an `uncons` operation followed by a `swap` operation.

Example:
```
1)  (1 2 3) unswons.

  [1]  (2 3) 1

2)  (1 2 3) unswons. swons.

  [1]  (1 2 3)
```
