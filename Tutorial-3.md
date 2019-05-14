# Conditional Bindings

In this tutorial we'll implement the third feature of our simple
budgeting application, namely specifying the budget and displaying a
message if the total expenses exceed the budget. In essence this
tutorial demonstrates conditional bindings.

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
limit, the budget, on the total amount of expenses allocated and
display an appropriate message indicating whether the limit was
exceeded.

We'll need a new input field for specifying the budget and a node in
which to store it, lets call it `budget`. Add a new text input element
with its value attribute bound to `int(budget)`, in order to convert
the string in the text input field to an integer. The input element
should be something similar to the following (if the node declarations
are specified inline):

```html
<input value="<% int(budget) %>"/>
```

Next we'll need to display the message somewhere. A paragraph `p`
element, below the total, will do. We'll use inline bindings to make
the code more succinct, however explicit bindings can be used as well.

Add the following underneath the element displaying the total.

```html
<p>
  <%
    case(
      total < budget : "Within budget.",
      "Budget exceeded!!!"
    )
  %>
</p>
```

To simplify the code the node `total` is bound to the total sum
allocated. Alternatively the functor node `food + electricity + water`
could have been used directly instead of the node `total`. 

_**Note**: there is no difference in efficiency between using the
`total` node or using the functor node directly. The value of the
functor node is only computed once, whenever one of its arguments
changes, even if it is referenced in more than one location._

Add a Tridash script tag (with attribute `language="tridash"`) with the following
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
"Within budget.", if the total is within the budget, and "Budget
exceeded!!!", if the budget has been exceeded.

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
      <p><label>Budget: <input value="<% int(budget) %>" /></label></p>
      <h2>Expenses:</h2>
      <p><label>Food: <input value="<% int(food) %>" /></label></p>
      <p><label>Electricity: <input value="<% int(electricity) %>" /></label></p>
      <p><label>Water: <input value="<% int(water) %>" /></label></p>
      <p><label><strong>Total:</strong> <input value="<% total %>" readonly></label></p>
      <hr>
      <p>
        <%
           case(
             total < budget : "Within budget.",
             "Budget exceeded!!!"
           )
        %>
      </p>
    </body>
</html>
```

### Let's try it out

Build the application, using the same build configuration file
(`build.yml`) and build command from the previous tutorial.

Open the `app.html` file in a web browser, and enter some initial
numbers in the budget and expenses fields:

![Snapshot of application showing the "Budget Exceeded!!!"
message.](img/tutorial3/snap1.png)

Notice that the message below the total says "Budget Exceeded!!!"
since the total of 300 did indeed exceed the budget of 100, with the
numbers in the snapshot above.

Now try increasing the budget:

![Snapshot showing the "Within Budget." message after increasing the
budget.](img/tutorial3/snap2.png)

The message changes to "Within Budget.". This demonstrates that the
value of a `case` functor node is recomputed if the values of any of
the condition nodes change.

Now try increasing some of the expenses, in order for the total to
exceed the budget again:

![Snapshot showing the "Budget Exceeded!!!" message after the expenses
are increased to exceed the budget once again.](img/tutorial3/snap3.png)

The message changes back to "Budget Exceeded!!!", demonstrating that
the value of the `case` functor node is also recomputed if the values
of any of the value nodes change, even if none of the condition nodes'
values have changed. Thus a `case` functor node is like any other
functor node in that its value is automatically recomputed if the
values of any of its argument nodes change.

## Improvements

Whilst the application we've implemented so far demonstrates the power
of functional bindings, it is rather lacking in that whether the
budget has been exceeded or not is only indicated by a simple text
message. The message has to be read in full to determine whether the
budget was exceeded, and changes in the message are hard to
notice. Some visual cues such as the message and total changing color
when the budget is exceeded would be helpful.

As an improvement of the application we would like the total sum and
message to be displayed in red if the total exceeds the budget and in
green if it is within the budget.

Let's start off by giving an id to the `input` element, which
displays the total, and the paragraph element, which displays the
message so that they can be reference from Tridash code. The `input`
element (next to "Total: ") is given the id `input-total` and the
paragraph element, in which the message is displayed, is given the
id `message`.

The value of the `color` node is the value of the color of the text in
which the total sum and message will be displayed. It should have the
value "green" when the total is within the budget and the value "red"
when the total exceeds the budget. This can be achieved by binding to
a `case` functor node. _The values "green" and "red" are simply CSS
color strings._

Add the following to the tridash script tag.

```
case(
  total < budget : "green",
  "red"
) -> color
```

The value of the `case` functor node is "green" if `total` is less
than `budget` and "red" otherwise. The case functor node is bound to
the `color` node.

The `color` node somehow has to be bound to the color of the text in
the `input-total` input element and in the `message` paragraph. The
text color is a style attribute of the elements. All style attributes
are grouped under a single subnode `style` of the HTML element node
(as is done when referencing style attributes from JavaScript). The
text color itself is the `color` style attribute, thus is referenced
by the `color` subnode of the `style` subnode of the HTML element
(`style.color`).

The `color` node is bound to the `color` style attribute of the
elements with the following (add to the tridash script tag):

```
color -> self.input-total.style.color
color -> self.message.style.color
```

Full `ui.html` code:

```html
<!doctype html>
<html>
    <head>
        <title>Budget App</title>
        <script language="tridash">
          :import(core)

          food + electricity + water -> total

          case(
            total < budget : "green",
            "red"
          ) -> color

          color -> self.input-total.style.color
          color -> self.message.style.color
        </script>
    </head>
    <body>
      <h1>Budget</h1>
      <p><label>Budget: <input value="<% int(budget) %>" /></label></p>
      <h2>Expenses:</h2>
      <p><label>Food: <input value="<% int(food) %>" /></label></p>
      <p><label>Electricity: <input value="<% int(electricity) %>" /></label></p>
      <p><label>Water: <input value="<% int(water) %>" /></label></p>
      <p><label><strong>Total:</strong> <input id="input-total" value="<% total %>" readonly></label></p>
      <hr>
      <p id="message">
        <%
           case(
             total < budget : "Within budget.",
             "Budget exceeded!!!"
           )
        %>
      </p>
    </body>
</html>
```

### Let's try it out

Enter some values for the expenses and budget such that the total
exceeds the budget.

![Snapshot with "Budget Exceeded!!!" displayed in
red.](img/tutorial3/snap4.png)

The message and total are now shown in red which provides an immediate
visual cue that the budget has been exceeded.

Now increase the budget (or decrease the expenses):

![Snapshot of "Within Budget." message displayed in
green.](img/tutorial3/snap5.png)

The color of the message and total is immediately changed to green,
which provides a noticeable indication that the situation has changed
(the budget has no longer been exceeded).

## Summary

In this tutorial you learned how to create conditional bindings using
the `case` operator which allows the value of a node to be
conditionally bound to the value of another node based on whether a
condition node evaluates to true.

***

Next: [Tutorial 4: Writing your own functions](tutorial-4)
