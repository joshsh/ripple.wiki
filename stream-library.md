The `stream:` library deals specifically with the stream-oriented aspect of Ripple.
It contains primitives for stream splitting and intersection, deduplication and pruning.

### both

This primitive forks a stream based on the top two items on the stack.
It pops its two arguments from the stack, then produces two solutions: a stack formed by pushing the first argument back onto the rest of the stack, and another by pushing the second argument.

Example:
```java
1)  1 2 3 both.

  [1]  1 3
  [2]  1 2
```

### count

This is a closed-world primitive which applies a mapping and counts the number of solutions.
It expects a single argument at the top of the stack a mapping.
It pushes the `op` operator to the top of the stack in order to activate the mapping,
then applies Ripple's default lazy evaluator to that stack and gathers all solutions.
It then pops the mapping from the original stack and replaces it with an integer representing the number of solutions found.

Examples:
```java
1)  1000 2000 both count.

  [1]  1000 2000 2

2)  "One, two, three stacks! Ah ah ah!" ("," split. each.) count.

  [1]  "One, two, three stacks! Ah ah ah!" 3

3) @list danny: <http://identi.ca/user/114>
4)  "Danny knows " (:danny. foaf:knows.) count. concat. " people" concat.

  [1]  "Danny knows 76 people"
```

### distinct

This primitive filters out solutions which have already been produced.  Two solutions (stacks) are identical if they are equal according to Ripple's natural order.
The Ripple Java implementation uses space-saving memo structures to keep track of sets of stacks.
The primitive takes no arguments, but allows the rest of the stack to be evaluated before memoizing solutions.

Examples:
```java
1)  42 (1 1 2 1 2 2) each.

  [1]  42 1
  [2]  42 1
  [3]  42 2
  [4]  42 1
  [5]  42 2
  [6]  42 2

2)  42 (1 1 2 1 2 2) each. distinct.

  [1]  42 1
  [2]  42 2
```

### each

This primitive produces a solution for each item in a list.
It expects one argument on the top of the stack: a list of items.
It pops the list from the stack, then for each item in the stack, it pushes the item to the rest of the stack, producing the resulting stack as a solution.

Examples:
```java
1)  (1 2 3) each.

  [1]  1
  [2]  2
  [3]  3

2)  "the rest of the stack" (1 2 3) each.

  [1]  "the rest of the stack" 1
  [2]  "the rest of the stack" 2
  [3]  "the rest of the stack" 3
```

### intersect

This primitive finds the intersection of two streams, in terms of shared solutions.
It expects two arguments at the top of the stack, which are interpreted as mappings.
It pops the arguments from the stack, then for each mapping, applies the mapping to the rest of the stack.
This produces two streams of solutions.
The solutions which appear in both streams are produced as top-level solutions.
This primitive uses the same strategy as `distinct` (see above) for memoizing solutions.

Example:
```java
1)  1 2 both.

  [1]  2
  [2]  1

2)  2 3 both.

  [1]  3
  [2]  2

3)  (1 2 both.) (2 3 both.) intersect.

  [1]  2
```

### limit

This primitive enforces a limit on the number of solutions produced.
It can be used in order to save time and to avoid exponential branching and memory issues.
It expects a single argument on the top of the stack: the number of solutions to allow.
It pops that number from the stack, then allows the rest of the stack to be evaluated.
If the number of solutions reaches the limit, a last solution is produced and the computational branch is terminated.

Examples:
```java
1)  (1 2 3) each. 2 limit.

  [1]  1
  [2]  2

2)  <http://identi.ca/user/114> foaf:knows. foaf:name. distinct. 5 limit.

  [1]  "Jim Hughes"
  [2]  "Keith Alexander"
  [3]  "John Goodwin"
  [4]  "Ross Singer"
  [5]  "Jim Hughes"
```

### require

This primitive enforces some boolean criterion to solutions accepted into the stream.
It expects a single argument at the top of the stack: a mapping which, when applied to the rest of the stack, should yield a boolean value (`true` or `false`).
It pops the mapping from the stack, then applies it to the rest of the stack to produce a stream of intermediate solutions.
If **at least one** of those intermediate solutions contains a `true` at the top of the stack, then the rest of the original stack (i.e. without the mapping) is produced as a top-level solution.

Example:
```java
)  <http://identi.ca/user/114> foaf:knows. foaf:name. distinct. ("J" starts-with.) require.

  [1]  "Jim Hughes"
  [2]  "John Goodwin"
  [3]  "Jon Phipps"
  [4]  "Jonas Halvorsen"
  [5]  "Jaakko Rajaniemi"
```

### scrap

This is the simplest possible primitive: it requires no arguments and it produces no solutions, regardless of its input.
It just makes the stack go away.
Like `require` (see above), it is useful for filters in which some solutions are accepted, while others are discarded.

Examples:
```java

1)  @list no-odd: dup. 2 mod. 0 equal. id scrap branch.
2)  137 :no-odd.

3)  42 :no-odd.

  [1]  42
```