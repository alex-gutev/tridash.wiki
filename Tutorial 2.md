# Functional Bindings

The bindings in the previous tutorial were pretty boring and
limited. Whatever was entered in the text field was simply displayed,
verbatim, below it. In-fact, this functionality is already offered by
many web frameworks and GUI toolkits. The real power of the Tridash
language comes from the ability to specify arbitrary functions in
bindings which are dependent on the values of more than a single
node. Moreover these bindings can be established in Tridash itself
without having to implement "transformer" or "converter"
interfaces/subclasses in a lower-level language.

## Simple Budgeting Application

In this tutorial we'll be implementing a very basic budgeting
application. The following are the desired features:

  - Allocate amounts to spend on a number of predefined expense
    categories.

  - Compute the total amount allocated.

  - Specify a limit on the total amount spent on expenses.

  - Indicate whether the total amount allocated exceeds the limit,
    with some visual cues such as the total amount turning red if it
    exceeds the limit.

We'll start with a very basic version and incrementally add features
and improve it.

### First Version

In the first version we'll focus on the first two features, allocating
an amount of money to different expenses and computing the total
amount allocated.

Begin with the following `ui.html` file:

```html
<!doctype html>
<html>
    <head>
        <title>Budget App</title>
        <script language="tridash">
          :import(core)

          food + electricity + water -> total
        </script>
    </head>
    <body>
      <h1>Budget App</h1>
      <p><label>Food: <input value="<% int(food) %>" /></label></p>
      <p><label>Electricity: <input value="<% int(electricity) %>" /></label></p>
      <p><label>Water: <input value="<% int(water) %>" /></label></p>
      <p><label><strong>Total:</strong> <input value="<% total %>" readonly></label></p>
    </body>
</html>
```

A lot is going on here, lets focus on the body of the HTML file for
now.

The body defines an interface with three text input fields for
entering the amount allocated to "Food", "Electricity" and "Water"
expenses, and a fourth readonly text field for displaying the total
amount allocated. Each field is bound, using inline node declarations,
to the nodes `int(food)`, `int(electricity)`, `int(water)` and `total`
respectively.

The `total` node is a simple node, similar to the nodes seen in the
previous tutorial. The remaining nodes are examples of `functor`
nodes. A functor node consists of an operator applied to zero or more
arguments. A binding is established between each of the arguments and
the functor node. Whenever the value of one of the arguments changes,
the value of the functor node is updated to the result of the
evaluation of the expression:

```
operator(argument1, argument2, ...)
```

In the functor node `int(food)` the operator is `int`, which simply
converts its single argument to an integer, and the argument is the
node `food`. With the `int` operator a two-way binding is established
between the argument and the functor node. The result of this is that
if another node (not the argument) is bound to the functor node, `node
-> int(argument)`, its value is converted to an integer and the value
of the argument node is updated to the integer value.

The value of the input element, corresponding to the amount allocated
to food, is implicitly bound to `int(food)`, thus when text is entered
in the input element, it is converted to an integer and the value of
the `food` node is set to the integer value. The same is true for the
electricity and water fields.


The bulk of the application logic is specified in the Tridash script
tag at the beginning of the file.

The first line, `:import(core)` is a special declaration which imports
all the nodes from the `core` module into the current module, _more on
modules later_. The only node we use from the `core` module is the
addition `+` operator.

The line `food + electricity + water -> total` is in effect
responsible for computing the total amount allocated and displaying it
in the "Total: " field. Lets break it down bit by bit.

A binding is established between the node `food + electricity + water`
and the node `total`. The former is a functor node with the `+`
operator.

The `+` operator is an infix operator, which means it can be placed
between its two arguments (infix notation), instead of being placed
before its arguments (prefix notation). The spaces between the infix
`+` operator and its argument nodes are mandatory as
`food+electricity+water` is a valid node identifier and is thus
interpreted as a single node. The infix notation is transformed to the
prefix notation `+(+(food, electricity), water)`. Both notations are
equivalent and either one can be written in the source file, provided
the operator is registered as an infix operator (_more on this
later_).

The `+` operator computes, you guessed it, the sum of the values of
its argument nodes. The first argument is the functor node `+(food,
electricity)` which computes the sum of the amount allocated to `food`
and `electricity`, and the second argument is `water`, thus the
functor node computes the total sum.

The total sum is bound to the `total` node which, recall, is bound to
the text field displaying the total amount allocated to all
expenses. Thus whenever the total amount allocated changes, the new
total is displayed in the text field next to "Total: ". The total
amount, itself, is updated, whenever the amount in one of the "Food:
", "Electricity: " or "Water: " text fields is changed by the user.

**Let's try it out.**

Create the following `build.yml` file:

```yaml
budget-app:
  sources:
    - path: ui.html
      node-name: ui

  output:
    path: budget-app.html
    backend: javascript
    type: html
    main-ui: ui
```

*Nothing much has changed in the build file since the last tutorial
other than the app name, the path to the source HTML UI file, and the
output file.*

Run the build command:

```sh
tridashc build.yml
```

Open the `budget-app.html` file in a web browser, and enter some
numbers in the text fields:

![Snapshot of application after entering some numbers in each field,
with the total sum displayed next to the Total
field.](img/tutorial2/snap1.png)

Notice that the total is computed and displayed in the text field next
to "Total: ".

_Until you enter a number in all fields you will see the output `NaN`,
in the text field next to "Total: ". This will be rectified in the
following tutorials._

Now try changing some of the amounts allocated:

![Snapshot after changing some of the allocated amounts, demonstrating
that the total sum is recomputed and the new sum is
displayed.](img/tutorial2/snap2.png)

Notice that the total amount allocated is automatically recomputed and
the new total is displayed next to "Total: ".

### Inline Functors

The app built in this tutorial example can be implemented more
succinctly by replacing the `total` node with `food + electricity +
water` in the inline node declaration within the `value` attribute of
the `input` element next to "Total: ".

```html
<p><label><strong>Total:</strong> <input value="<% food + electricity + water %>" readonly></label></p>
```

## Summary

In this tutorial you learned how to create bindings involving a
function of the values of two or more nodes. Whenever the value of one
of the argument nodes changes, the function is re-evaluated to compute
the new value of the node.

***

Next: [Tutorial 3: Conditional Bindings](tutorial-3)
