# Subnodes

We've already encountered subnodes in the previous tutorials, however
they were only glanced at. This tutorial explains subnodes in detail
and demonstrates how you can create subnodes of your own nodes. This
will be used to fix the second issue in our budgeting application.

## Subnodes in Depth

A subnode is a node which references a particular value, out of a
dictionary of values, stored in a parent node. The syntax for subnodes
is the following:

```
parent.key
```

where `parent` is the parent node containing the dictionary of values
and `key` is the key identifying which value in the dictionary is
referenced. `parent.key` is itself a node, in-fact the declaration,
above, is a functor node with operator `.`, `.(parent, key)`. The `.`
operator is syntactically special in that no space is required between
`parent` and `key`.

An implicit two-way binding is established between the node
`parent.key` and `parent`. The binding `parent -> parent.key` has a
function which retrieves the dictionary entry `key`, from the value of
`parent`. The binding in the reverse direction, `parent.key -> parent`
has the function of creating a dictionary with the value of the entry
`key` being the value of the node `parent.key`. If `parent` is bound
to multiple subnodes, the value of `parent` is a dictionary with an
entry for each subnode.

Example:

```
parent.key1 -> parent
parent.key2 -> parent
```

Will result in the value of parent being a dictionary with two
entries: `key1` with value equal to the value of `parent.key1` and
`key2` with value equal to the value of `parent.key2`.

This is the means by which dictionaries are created, by binding the
subnode to another node.

Example:

```
x -> parent.key1
y -> parent.key2
```

## Subnodes in Meta-nodes

A meta-node can evaluate to a dictionary, by establishing an explicit
binding to a subnode of the meta-node. The meta-node can be referenced
explicitly within its body by the special `self` node, introduced in
[Tutorial 4](tutorial-4). Thus to create a meta-node which evaluates
to a dictionary of values, bind to a subnode of `self`, e.g. `x ->
self.x`.

_**Note**: If there is an explicit binding to `self`, the meta-node no
longer evaluates to the value of the last node in its body._

The following is an example of a meta-node which takes two arguments
and evaluates to a dictionary with two entries: `sum` &mdash; the sum of
the two arguments and `difference` &mdash; the difference of the two
arguments.

```
sum-diff(a,b): {
   a + b -> self.sum
   a - b -> self.difference
}
```

## Fixing Issue #2 in Budgeting Application

Recall that the second issue with our budgeting application was that
it does not check whether the numbers entered are valid. Negative
numbers may be entered in any of the fields, which may lead to a
single expense exceeding the budget, however the application still
reports "Within Budget".

One simple way to fix this issue is to check whether the values of
`budget`, `food`, `electricity` and `water` are greater than or equal
to `0`, using the `case` operator. But rather than writing a `case`
expression for each node, the parsing and validation logic can be
encapsulated in a meta-node.

We'll create a `validate` meta-node that takes a single argument `x`,
attempts to parse a real-number from `x`, and checks that the parsed
number is greater than or equal to zero. The error handling convention
of indicating failure with the `fail` subnode will be followed.

The first step in the implementation of the meta-node is to parse the
real-number from the argument and return it in the `value`
subnode. This is achieved using the `parse-real` meta-node as in the
previous tutorial.

```
parse-real(x) -> parse-x
parse-x.value -> self.value
```

The `value` subnode is bound directly to `self.value`, i.e. not using
the `?->` operator, since failure is indicated by binding to the
`self.fail` node. If the `?->` operator were used, no updating of
values would occur, in any instances of `validate` and their
observers, in the case that `parse-real` fails, which is not
desirable. It is desirable to leave it up to the code making use of
`validate` to determine whether values should be updated if `validate`
fails.

_In the next release you'll be able to control, you'll be able to
control up to which point in the path value updating is
suppressed. This will allow you to use the `?->` operator from inside
meta-nodes._

The next step is to perform the actual validation, i.e. to indicate
failure if `x` is less than `0`. Failure should also be indicated if
`parse-real` failed thus the `self.fail` node should be true if either
`parse-x.fail` is true or `parse-x.value < 0`. This is implemented by the
following:

```
parse-x.fail or parse-x.value < 0 -> self.fail
```

_The `or` meta-node, which is also an infix operator, evaluates to
true if any of its arguments evaluate to true._

The full implementation of the `validate` meta-node is the following:

```
validate(x) : {
  parse-real(x) -> parse-x
  parse-x.value -> self.value
  parse-x.fail or parse-x.value < 0 -> self.fail
}
```

To fix the second issue with our application, `parse-real` can be replaced
with `validate` in the bindings to `parse-budget`, `parse-food`,
`parse-electricity` and `parse-water`.

```
validate(in-budget) -> parse-budget
validate(in-food) -> parse-food
validate(in-electricity) -> parse-electricity
validate(in-water) -> parse-water
```

The error message can also be changed to specify that a number greater
 than or equal to zero should be entered.

```
"Please enter a valid number >= 0" -> error-message
```

The remainder of the application is left unchanged.

### Let's try it out

Build and run the application, and enter negative values in some of
the fields:

![Snapshot showing a negative value entered in the electricity
field. The total is not recomputed, instead an error message is
printed.](img/tutorial6/snap1.png)

The error message was printed next to the field with the invalid
value, in this case electricity, and the total was left unchanged.

## Summary

In this tutorial you learned how to create your own subnodes, and how
to utilize subnodes to signal failure with a `fail` subnode. This was
used to add further input validation to the budgeting application,
thus fixing the second issue.

***

Next: [Tutorial 7: Outer Node References](tutorial-7)
