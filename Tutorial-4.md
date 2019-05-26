# Writing your own functions

In this tutorial you'll learn how to create your own functions, which
can be used in functional bindings. Another factor which distinguishes
Tridash from frameworks/toolkits, which offer bindings, is that new
functions can be written in the same language, as the language in
which the bindings are declared, rather than having to be implemented
in a lower-level language.

## Definition Operator

New functions, referred to as meta-nodes, are defined using the
special `:` operator, which has the following syntax:

```
function(arg1, arg2, ...) : {
   declarations...
}
```

The left-hand side contains the function name (`function`) followed by
the argument list in brackets, where each item (`arg1`, `arg2`, ...)
is the name of the node to which the argument at that position is
bound.

The right-hand side, of the `:` operator, contains the declarations
making up the body of the function, which may consist of any Tridash
node declaration. As with global node declarations, nodes are
implicitly created when they are first referenced. However, these
nodes are local to the scope of the meta-node body and cannot be
referenced from outside the meta-node. Furthermore the scope of the
meta-node's body does not inherit the nodes declared in the outer
scope. This means that if a global node `x` is declared, and a node
`x` is referenced from within the body of a meta-node, it refers to
the node which is local to the meta-node (a new node is created at the
first reference) and not the global node. A global node `x` can be
referenced from within a meta-node using `..(x)` where `..` is the
outer node reference operator (_more on this later_).

Expressions, with the meta-node as an operator, evaluate to the value
of the last node in the `declarations` list comprising the body. The
curly braces `{` and `}` are optional if the meta-node body consists
of a single declaration.

Alternatively an explicit binding to the meta-node, which is
referenced by the `self` node, can be established. In that case the
value of the expression, with the meta-node as the operator, is the
value of the node to which the `self` node is bound, rather than the
last node in the body.

### Examples:

```
# Add two numbers

add(x, y) : x + y
```

_The line beginning with `#` is a comment. Comments are preceded by a
`#` and extend till the end of the line._

In the example, above, a meta-node `add` is declared which takes two
arguments, bound to the local nodes `x` and `y`. The function body
consists of a single node declaration (hence the curly braces were
omitted) `x + y` which creates a functor node that computes the sum of
`x` and `y`. The meta-node expression evaluates to the value of `x +
y` since it is the last node in the body.

The following examples demonstrate recursive meta-nodes:

```
# Computes the factorial of n

factorial(n) : {
  case(
    n > 1 : n * factorial(n - 1),
    1
  )
}
```

The following example demonstrates tail-recursive
meta-nodes. Tail-recursive meta-nodes are guaranteed to use a constant
`O(1)` amount of space, regardless of the depth of the recursion. This
can also be guaranteed for the general case of meta-nodes appearing in
expressions at tail position, however currently this has to be
indicated explicitly *more on this later*.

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

This example also demonstrates nested meta-nodes. The meta-node `iter`
is nested in the `factorial` meta-node and can only be referenced from
within its body. If the meta-node `iter` is referenced at global scope
or in the body of another meta-node it refers to the meta-node defined
in the scope, in which the reference occurs, and not the `iter`
meta-node defined in the body of the `factorial` meta-node.

## Color Scale

Our current application displays some nice visual cues, in the form of
color, which allow us to see, at a glance, whether the budget has been
exceeded. However the visual cues are still quite limited, giving only
a binary indication of whether the budget was exceeded or not. It
would be nice if besides showing whether the budget is exceeded, the
color also indicates how much of the budget has been used.

In this tutorial we'll enhance the budget application by displaying
the total in a color that is between green and red depending on how
close the total amount is to the budget.

### Interpolation

Our goal is to linearly interpolate the color green and red depending
on where the total amount allocated lies between zero and the
budget. This is where meta-nodes will come in handy.

We'll start off by writing a linear interpolation meta-node `lerp`.

```
lerp(a, b, alpha) : lo + alpha * (b - a)
```

The value of the meta-node is the value between `a` and `b` at the
fraction `alpha`.

Let's write another handy meta-node for creating a CSS `hsl` color
string out of hue, saturation and lightness components.

_Interpolation is done in the HSL color space, rather than the RGB
color space as it provides better results._

```
make-color(h, s, l) :
   "rgb(" + h + "," + s + "%," + l + "%)"
```

The next step is to compute the interpolation coefficient `alpha`
based on where the total sum lies between zero and the budget.

To make sure that the interpolation coefficient is between 0 and 1,
we'll write a clamp meta-node, that clamps a value to a given range:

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
clamp((total + 1) / (budget + 1), 0, 1) -> scale
```

_`1` was added to the total and budget to prevent division by zero in
the case that `budget` is equal to `0`. This obviously does not work
if `budget` is equal to `-1` however this will be handled in the
following tutorials._

And now finally we'll compute the color making use of the `lerp`
meta-node we implemented earlier:

```
make-color(
   lerp(0, 120, 1 - scale),
   90,
   45
) -> color
```

The hue is linearly interpolated between green `120` and red `0`,
depending on where the total lies between `0` and the `budget`. `1 -
scale` was used as the interpolation coefficient since we want a hue
closer to red `0`, for a total closer to the budget, `scale` closer to
`1`, and a hue closer to green `120` for a total closer to `0`.

### Let's try it out

Build the application and open the resulting `app.html` file in a web
browser.

Enter some initial values for the budget and expense totals. Start off
with low expense totals such that the total expenses are well within
the budget:

![Snapshot of application with total expenses well within budget,
showing the total and message in bright green.](img/tutorial4/snap1.png)

The color of the total and message is a bright green as in the
previous tutorial.

Now start increasing the expenses to bring the total closer to the
budget:

![Snapshot of application with total expenses closer to half of the
budget, showing the total and message in a greenish-yellow
color.](img/tutorial4/snap2.png)

![Snapshot with total expenses amounting to half of budget, showing
the total and message in a yellow-orange
color.](img/tutorial4/snap3.png)

The color of the text message gradually starts changing to red the
closer the total expenses are to the budget.

Now finally increase the expenses till the total exceeds the budget:

![Snapshot with total expenses exceeding budget, showing the total and
message in a bright red color.](img/tutorial4/snap4.png)

The color of the total and text message changes to a bright red as in
the previous tutorial.

## Summary

In this tutorial you learned how to create your own functions,
referred to as meta-nodes, which can be used later in functor node
expressions. Furthermore, the functions were written in the same
language as the binding declarations.

_Functions are referred to as meta-nodes since they are nodes,
themselves, which describe how the values of other nodes (referred to
as meta-node instances) are computed, hence are meta-nodes._

***

Next: [Tutorial 5: Error Handling](tutorial-5)
