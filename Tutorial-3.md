# Conditional Bindings

In this tutorial we'll implement the third feature of our simple
budgeting application, namely specifying a limit on the total expenses
and displaying a message if the total amount allocated exceeds the
limit. In essence this tutorial will demonstrate conditional bindings.

## Case Operator

Conditions are specified using the special `case` operator. The `case`
operator is special in that it has a special syntax to make it more
readable.

The syntax of the case operator is as follows:

```
case(
  condition-1 : value-1,
  condition-2 : value-2,
  ....
  default-value
)
```

Each argument is of the form `condition : value` where `condition` is
the condition node and `value` is the corresponding value node. The
last argument may also be of the form `value`, that is there is no
condition node, in which case it becomes the default or else value.

The value of the `case` functor is the value of the value node
corresponding to the first condition node which has a true value (any
non-zero value) or the value of the default node (if any), when all
condition nodes have a false value.

**Example:**

```
case(
  a > b : a - b
  b > a : b - a
  0
)
```

If the node `a > b` evaluates to true the value of the `case` node
becomes the value of `a - b`, otherwise if `b > a` evaluates to true
the value of the `case` node becomes the value of `b - a`. If neither
`a > b` nor `b > a` evaluate to true the value of the case node
becomes `0`.

If the default value node is omitted and no condition node evaluates
to true, the `case` node evaluates to a `null` value.


## Budget Application Version 2.0

The feature we would like to implement is the ability to specify a
limit on the total amount of expenses allocated and display an
appropriate message indicating whether the limit (the budget) was
exceeded.

We'll need a new input field for specifying the limit and a node in
which to store the limit, lets call it `limit`. Add a new text input
element with its value attribute bound to `int(limit)`, in order to
convert the string in the text input field to an integer. The input
element should be something similar to the following (if inline node
declarations are used):

```html
<input value="<% int(limit) %>"/>
```

Next we'll need to display the message somewhere. A paragraph `p`
element, below the total, will do. We'll use inline bindings to make
the code more succinct, however explicit bindings can be used as well.

Add the following underneath the element displaying the total.

```html
<p>
  <%
    case(
      total < limit : "Within budget.",
      "Budget exceeded!!!"
    )
  %>
</p>
```

To simplify the code the node `total` is bound to the total sum
allocated. Alternatively the sum `food + electricity + water` could
have been used instead of the node `total`.

Add a Tridash script tag (`language="tridash"`) with the following
contents:

```
:import(core)

food + electricity + water -> total
```

And modify the input element displaying the total, next to "Total: ",
to be bound to the node `total` instead of `food + electricity +
water`.

```html
<input value="<% total %>"/>
```

Now we have a working application which should display the message
"Within budget." if the total is within the budget and "Budget
exceeded!!!" if the budget has been exceeded.

Here's the full `ui.html` file:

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
      <h1>Budget</h1>
      <p><label>Budget: <input value="<% int(limit) %>" /></label></p>
      <h2>Expenses:</h2>
      <p><label>Food: <input value="<% int(food) %>" /></label></p>
      <p><label>Electricity: <input value="<% int(electricity) %>" /></label></p>
      <p><label>Water: <input value="<% int(water) %>" /></label></p>
      <p><label><strong>Total:</strong> <input value="<% total %>" readonly></label></p>
      <hr>
      <p>
        <%
           case(
             total < limit : "Within budget.",
             "Budget exceeded!!!"
           )
        %>
      </p>
    </body>
</html>
```

### Let's try it out

Build the application, using the build command from the previous
tutorials. _The `build.yml` file is unmodified since the last tutorial
unless you saved the source file under a different name._

Open the `app.html` file in a web browser, and enter some initial
numbers in the budget and expenses fields:

![Snapshot of application with exceeded budget](img/tutorial3/snap1.png)

Notice that the message below the total says "Budget Exceeded!!!"
since the total of 300 did indeed exceed the budget of 100, with the
numbers in the snapshot above.

Now try increasing the budget:

![Snapshot after increasing budget](img/tutorial3/snap2.png)

The message changes to "Within Budget.". This demonstrates that the
value of a `case` functor node is recomputed if the values of any of
the condition nodes change.

Now try increasing some of the expenses, in order for the total to
exceed the budget again:

![Snapshot after increasing expenses in order to exceed budget](img/tutorial3/snap3.png)

The message changes back to "Budget Exceeded!!!", demonstrating that
the value of the `case` functor node is also recomputed if the values
of any of the value nodes change, even if none of the condition nodes'
values have changed. Thus a `case` functor node is like any other
functor node in that its value is automatically recomputed if the
values of any of its argument nodes change.
