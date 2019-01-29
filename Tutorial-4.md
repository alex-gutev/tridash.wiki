# Writing your own functions

In this tutorial you'll learn how to create your own functions, which
can be used in functional bindings. Another factor which distinguishes
Tridash from frameworks/toolkits, which offer bindings, is that new
functions can be written in the same language, as the language in
which the bindings are declared, rather than having to be implemented
in a lower-level language.

## Definition Operator

New functions, referred to as `meta-nodes`, are defined using the
special `:` operator, which has the following syntax:

```
function(arg1, arg2, ...) : {
   declarations...
}
```

The left-hand side consists of the function name (`function`) followed
by the argument list in brackets, where each item (`arg1`, `arg2`,
...) is the name of the node to which the argument at that position is
bound.

The right-hand side, of the `:` operator, contains the declarations
making up the body of the function, which may consist of any Tridash
node declaration. As with node global node declarations, nodes are
implicitly created when they are first referenced withing the body of
the function. These nodes are, however, local to the scope of the
function body and cannot be referenced from outside the
function. Furthermore the scope of the function's body does not
inherit the node's declared in the outer scope, that is if a global
node `x` is declared, and a node `x` is reference from within the body
of a function, it refers to the node which is local to the function (a
new node is created if necessary) and not the global node. A global
node `x` is referenced from within a function using `..(x)` where `..`
is the outer node reference operator (_more on this later_).

The curly braces `{`, and `}` simply group a set of node declarations
into a single node declaration. The return value of the function is
the value of the last node in the declaration's list. If the function
consists of a single declaration the curly braces may be omitted.

### Examples:

```
# Add two numbers

add(x, y) : x + y
```

The line beginning with `#` is a comment. Comments are preceded by a
`#` and extend to the end of the line.

In the above example, the a function `add` is declared which takes two
arguments, bound to the local nodes `x` and `y`. The function body
consists of a single node declaration (hence why the curly braces were
omitted) `x + y` which creates a functor node that computes the sum of
`x` and `y`. The value of this node (the sum) is the return value of
the function since it is the last node in the declaration list.


```
# Computes the factorial of n

factorial(n) : {
  case(
    n > 1 : n * factorial(n - 1),
    1
  )
}
```


```
# Tail recursive factorial

factorial(n) : {
  iter(n, acc) : {
    case(
      n > 1 : iter(n - 1, n * acc),
      acc
    )
  }

  iter(n, 1)
}
```

## Color Scale

Our current application displays some nice visual cues, in the form of
color, which allow us to see, at a glance, whether the budget has been
exceeded. However the visual cues however are still quite limited,
giving only a binary indication of whether the budget was exceeded or
not. It would be nice if besides showing whether the budget is
exceeded, the color also indicates how much of the budget has been
used.

In this tutorial we'll enhance the budget application by displaying
the total in a color that is between green and red depending on how
close the total amount is to the budget.

### Interpolation

Our goal is to linearly interpolate the color green and red depending
on where the total amount allocated lies between zero and the
budget. This where functions will come in handy.

We'll start off by writing a linear interpolation `lerp`.

```
lerp(a, b, alpha) : lo + alpha * (b - a)
```

The function returns a value that is at the fraction `alpha` between
`a` and `b`.

This function will be applied on the individual red green and blue
components of the color to produce the in-between color. But first
lets create another handy function to produce a CSS RGB color string
out of red, green and blue values:

```
make-color(red, green, blue) :
   "rgb(" + red + "," + green + "," + blue + ")"
```

The next step is to compute the interpolation coefficient `alpha`
based on where the total sum lies between zero and the budget.

To make sure that the interpolation coefficient is between 0 and 1,
we'll write a clamp function, that clamps a value to a given range:

```
clamp(x, min, max) :
   case (
      x < min : min,
      x > max : max,
      x
   )
```

And compute the coefficient clamped to the range [0, 1].

```
clamp(real(total) / limit, 0, 1) -> scale
```

And now finally we'll compute the color making use of the `lerp`
function we implemented earlier:

```
make-color(
   lerp(0, 255, scale),
   lerp(0, 255, 1 - scale),
   0
) -> color
```

### Let's try it out

Build the application and open the resulting `app.html` file in a web
browser.

Enter some initial values for the budget and expense totals. Start off
with low expense totals such that the total expenses are well within
the budget:

![Snapshot of application with total expenses well within budget.](img/tutorial4/snap1.png)

The color of the total and message is a bright green as in the
previous tutorials.

Now start increasing the expenses to bring the total closer to the
budget:

![Snapshot of applicaton with total expenses closer to half of the budget.](img/tutorial4/snap2.png)

![Snapshot with total expenses amounting to half of budget.](img/tutorial4/snap3.png)

The color of the text message gradually starts changing to red the
closer the total expenses are to the budget.

Now finally increase the expenses till the total exceeds the budget:

![Snapshow with total expenses exceeding budget.](img/tutorial4/snap4.png)

The color of the total and text message is a bright red as in the
previous tutorials.
