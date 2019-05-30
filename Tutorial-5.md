# Error Handling

In all the tutorials till this point, our budgeting application has
had a serious flaw. If invalid, non-numeric, data is entered in any of
the text fields, for the budget and expenses, or some fields are left
empty, the resulting total is `NaN`. Worse still the application
doesn't check for invalid numeric data such as negative numbers.

The following functionality has to be implemented:

   1. Check whether data entered in the text fields is actually
      numeric data. If not print an appropriate error message.
   2. Validate the numeric data, checking that the numbers entered are
      positive.

## Value and Fail Subnodes

To address point 1. there is a builtin meta-node `parse-real`, which
attempts to parse a real-valued number from its argument. Instances of the meta-node contain two subnodes:

   - `value` -- containing the parsed value if successful.
   - `fail` -- true if there was an error parsing a numeric value from
     the argument, false if parsing was successful.

Thus to obtain the actual parsed numeric value, the `value` subnode,
of the `parse-real` instance node has to be referenced rather than
referencing the instance directly.

```
parse-real(input).value -> x
```

However it also has to be checked that parsing was successful, which
is done by checking whether the `fail` subnode is true. Thus to avoid
having `x` evaluate to `NaN`, the value of `fail` can be checked, and
only if it is false will `x` evaluate to the value of
`parse-int(input).value`, otherwise it will evaluate to some "default"
value, e.g. `0`. This can achieved using the `case` functor:

```
parse-real(input) -> parse-input

case(
  not(parse-input.fail) : parse-input.value,
  0
)
```

_The `not` meta-node is the logical negation of its argument._

At a first glance this should suffice in solving the first issue with
our application, however checking the result of parsing for each text
entry is tedious. In-fact we had to create a whole new node
`parse-input` to avoid having to type `parse-int(input)` multiple
times. Furthermore, `0` is not exactly an appropriate "default" value,
as this will cause the value of the total to change, which is not
desired. What is desired is for the total and the message to only be
updated if parsing was successful. The current total and message
should be retained if parsing fails.

## Short-Circuiting Bindings

To achieve the desired behaviour a binding is required that is only
active if a condition holds true. Such a feature exists and is known
as short-circuiting bindings.

```
condition -> (x -> y)
```

In the short-circuiting binding above, the value of the node `y` will
only be updated to the value of the node `x` if the value of the node
`condition` is true. If `condition` evaluates to false, changes in the
value of `x` will not trigger changes in the value of `y`.

This can be utilized to fix the first issue in the following manner:

```
parse-real(input) -> parse-input
not(parse-input.fail) -> (parse-input.value -> x)
```

This is such a common idiom that a special macro operator `?->` is
provided that is equivalent to the above.

_`case` and `?->` are implemented as macro nodes which expand to
declarations involving the language primitives. The ability to add
user-defined macro-nodes will be added in a future release._

Thus the above can be rewritten as:

```
parse-real(input) ?-> x
```

## Fixing the First Issue

To fix the first issue with the application, nodes have to be created
to store the string contents of the input fields. These will have the
same identifiers as the nodes storing the parsed numeric values,
however prefixed with `in-`.

Replace `real(budget)`, `real(food)`, `real(electricity)` and
`real(water)` with `in-budget`, `in-food`, `in-electricity` and
`in-water`, respectively, in the inline declarations within the
`value` attributes of the input fields.

```html
<p><label>Budget: <input value="<?@ in-budget ?>" /></label></p>
<h2>Expenses:</h2>
<p><label>Food: <input value="<?@ in-food ?>" /></label></p>
<p><label>Electricity: <input value="<?@ in-electricity ?>" /></label></p>
<p><label>Water: <input value="<?@ in-water ?>" /></label></p>
```

Insert the following in the Tridash code tag at the top of the file:

```
parse-real(in-budget) -> parse-budget
parse-real(in-food) -> parse-food
parse-real(in-electricity) -> parse-electricity
parse-real(in-water) -> parse-water
```

This simply binds the `parse-real` instances to nodes in order to
avoiding retyping the full `parse-real` expression.

And finally add the following, which establishes the bindings of the
`parse-real` instances to the nodes which store the parsed numeric
values, namely `budget`, `food`, `electricity`, `water`.

```
parse-budget ?-> budget
parse-food ?-> food
parse-electricity ?-> electricity
parse-water ?-> water
```

Since the bindings are established using the `?->` operator, the nodes
on the right hand side will only be updated to the parsed numeric
values if parsing was successful.

### Let's try it out

Enter valid numbers in all the text fields and then change the
contents of one the text fields to a non-numeric value:

![Snapshot of application with the contents of the electricity text
field set to a non-numeric value. Neither the total displayed, nor the
message nor the color have changed.](img/tutorial5/snap1.png)

The total, message and color are unchanged, unlike in the
previous tutorials where the total changed to `NaN`.

## Error Feedback

Whilst the total does not change to `NaN` if non-numeric data was
entered in the text fields, there is no feedback to the user that
something is wrong.

We'd like to display error messages next to each text field, thus
we'll change the body of the HTML file to the following:

```html
      <p><label>Budget: <input value="<?@ in-budget ?>" /></label> <?@ error-budget ?></p>
      <h2>Expenses:</h2>
      <p><label>Food: <input value="<?@ in-food ?>" /> <?@ error-food ?></label></p>
      <p><label>Electricity: <input value="<?@ in-electricity ?>" /> <?@ error-electricity ?></label></p>
      <p><label>Water: <input value="<?@ in-water ?>" /></label> <?@ error-water ?></p>
      <p><label><strong>Total:</strong> <input id="input-total" value="<?@ total ?>" readonly></label></p>
```

The added `error-` nodes will hold the error message if any. This can
be achieved using the case functor:

```
case(
  parse-budget.fail : "Please enter a valid number",
  ""
) -> error-budget
```

However this is such a common idiom that there is a builtin `|-`
meta-node, in the `core`, module which evaluates to its second
argument only if the first argument is true. The `|-` meta-node is
also registered as an infix operator thus can be written between its
arguments.

Add the following to the code tag in order to display feedback to the
user:

```
# Error Message
"Please enter a valid number" -> error-message

# Error Feedback
parse-budget.fail |- error-message -> error-budget
parse-food.fail |- error-message -> error-food
parse-water.fail |- error-message -> error-water
parse-electricity.fail |- error-message -> error-electricity
```

### Let's try it out

Build and run the application. Enter some non-numeric value in some of
the text input fields.

![Snapshot of application showing error feedback on input fields where
non-numeric values have been entered.](img/tutorial5/snap2.png)

Notice the error messages displayed next to the input fields with
non-numeric values.

Now try changing the input fields back to numeric values.

![Snapshot of application after all input fields were changed back to
numeric values.](img/tutorial5/snap3.png)

The error messages disappear and the application resumes as normal,
computing the new total and adjusting the color.

This fixes the first issue with our application. As an exercise you
can try to make the background of the text fields change to "red" if
non-numeric values are entered in them. Hint to change the background
colour of an element use the `style.backgroundColor` subnode.

## Initial Values

The issue with non-numeric data being entered in the text fields is
fixed, however there is still an issue with the initial values. The
initial values of the text input fields are empty and thus the values
of the nodes `budget`, `food`, `electricity` and `water` are initially
empty (`null`). This results in behaviour which is not entirely
correct, until a numeric value is entered in all the input fields. In
this application the total is not computed until a value is entered in
all text fields, however the message "Within Budget" is displayed,
even if the subtotal of the fields, in which a value has been entered,
exceeds the budget.

A node may be given an initial value, which is set as soon as the
application is launched. The setting of the initial value is treated
as a value update, the same as any node value update, from
`null`. Binding a node to a constant value is interpreted as giving it
an initial value.

```
0 -> x
```

In the above example node `x` is given the initial value `0`. Nodes
can also be given initial values which involve more complicated
expressions and even reference other nodes, provided they are constant
nodes. Constant nodes are nodes with a constant value, that does not
change throughout the execution of the application. In-effect constant
nodes only have an initial value and do not depend on the values of
other non-constant nodes. The `error-message` node, seen earlier in
[Error Feedback](#error-feedback), is an example of a constant node.

Let's give each of the `in-budget`, `in-food`, `in-electricity` and
`in-water` nodes an initial value of `0`.

Add the following to the Tridash code tag in the `ui.html` file:

```
0 -> in-budget
0 -> in-food
0 -> in-electricity
0 -> in-water
```

When running the application all text fields will be initialized to
the value `0`.

![Snapshot of initial state of application. All fields are initialized
to 0 and the "Budget Exceeded" message is displayed in
red.](img/tutorial5/snap4.png)

Since we gave initial values to the `in-*` nodes, and there is an
implicit two-way binding between these nodes and the contents of the
text fields, the contents of the text fields are immediately
initialized to `0`. This demonstrates that the setting of the initial
node value is treated the same as any other node value update.

Had we instead given the initial values to the `budget`, `food`,
`electricity` and `water` nodes directly, the initial values would not
be reflected in the input fields.

## Summary

In this tutorial you were introduced to the following error handling
idioms:

- The use of `fail` subnodes to indicate the failure of an operation.
- The use of short-circuiting bindings to prevent the values of nodes
  being updated in the case of failure.
- The `?->` and `|-` operators for simplifying error handling code.
- Initial values.

***

Next: [Tutorial 6: Subnodes](tutorial-6)
