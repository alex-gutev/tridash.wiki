# Outer Node References

This tutorial shows how nodes declared in an outer scope can be
referenced from inside a meta-node.

Recall from [Tutorial 4](tutorial-4), that any node declared inside
the body of a meta-node is local to the scope of the body, even if it
has the same name as a node in the global scope. This leaves us with
no way to reference the non-local node, from within the body of a
meta-node, which is not passed as an argument. Being able to reference
node defined in an outer scope is particularly useful for application
values or global parameters.

## Referencing Non-Local Nodes

The outer operator `..` searches up the scope, starting from the scope
in which the meta-node is defined, for a node with a given identifier.

Example.

```
x

addx(y) : ..(x) + y
```

In the example, above, the node `x` in the global scope is referenced
within the body of the `addx` meta-node.

What actually happens behind the scenes is that an additional argument
is added to the `addx` meta-node and node `x` is implicitly added to
the argument list of each instance of `addx`. Thus the definition
`addx` can be thought of as the following:

```
addx(y, ..(x)) : ..(x) + y
```

and each instance `addx(node)` can be thought of as `addx(node, x)`.

The consequence of this is that the outer-node referenced, `x`, is
treated just like any other argument, that's a binding is established
between `x` and all instances of the `addx` meta-node. Changes in the
value of `x` will trigger an update in the values of all instances of
`addx`. This implicit argument is also added to all meta-nodes which
contain an instance of `addx` in their body.

The following example demonstrates the use of the `..` operator to
reference a node from a nested meta-node.

```
add(x, y) : {
  addx(y) : ..(x) + y
  addx(y)
}
```

In the example the outer node `x`, referenced from within the `addx`
meta-node is the node `x` in the scope of the body of the `add`
meta-node.

## Global Color Nodes

So far we have a basic working budgeting application. However the
colors used to indicate within budget and budget exceeded are
hard-coded. While red and green are good choices in the general case,
the user may prefer different colors are would like to adjust the
saturation and brightness of the colours.

Before we begin let's encapsulate colors in a meta-node, with each of
the components as subnodes.

Let's create a `Color` meta-node that takes the hue, saturation and
luminance as arguments and creates a dictionary with three entries
`hue`, `saturation` and `luminance`.

```
Color(h, s, l) : {
    h -> self.hue
    s -> self.saturation
    l -> self.luminance
}
```

Let's create another meta-node `lerp-color` which simply linearly
interpolates all the components of two colors, using the `lerp`
meta-node we implemented in [Tutorial 4](tutorial-4).

```
lerp-color(c1, c2, alpha) : {
    Color(
        lerp(c1.hue, c2.hue, alpha),
        lerp(c1.saturation, c2.saturation, alpha),
        lerp(c1.luminance, c2.luminance, alpha)
    )
}
```

Finally let's change the `make-hsl` function to take a single
argument, which is expected to be a dictionary with the color
components.

```
make-hsl(c) :
    "hsl(" + c.hue + "," + c.saturation + "%," + c.luminance + "%)"
```

To clean up the code further, it is beneficial if the interpolation of
the colors is performed inside a meta-node rather than having it
littering the global scope. We'll create a meta-node `compute-color`
which takes as arguments the total expenses and budget and computes
the interpolated color. The two colors are not passed as arguments,
rather they will be assumed to be stored in the global meta-nodes
`in-budget-color`, the within budget color, and `out-budget-color`,
the budget exceeded color.

```
compute-color(total, budget) : {
    clamp((total + 1) / (budget + 1), 0, 1) -> scale
    make-hsl(lerp-color(..(in-budget-color), ..(out-budget-color), scale))
}
```

The two colors are referenced using the outer node `..` operator.

_This a rather contrived example since the two colors could have easily
been passed as arguments, and in-fact it would have resulted in
cleaner and more reusable code, however this example suffices
demonstrating outer node references._

Finally let's give the `in-budget-color` and `out-budget-color` nodes
initial values:

```
# Set initial value of in-budget-color to green
Color(120, 90, 45) -> in-budget-color

# Set initial value of out-budget-color to red
Color(0, 90, 45) -> out-budget-color
```

**Note**: The initial value declarations can be placed before or after
the `compute-color` meta-node definition. It makes no difference.

The `in-budget-color` node was given an initial green color value (Hue
= 120) and the `out-budget-color` node was given an initial red color
value (Hue = 0).

### Let's try it out

There is no change in the behavior of the application between this
tutorial and the previous tutorial however there is a change in the
structuring of the code. Try changing the two colors and play around
with the saturation and luminance values. _Remember to recompile after
each change._

```
# Set in-budget-color to blue
Color(240, 100, 50) -> in-budget-color
```

![Snapshot with within budget color changed to
blue.](img/tutorial7/snap1.png)

This version of the application does not present new features over the
previous version however presents a significant improvement in the
maintainability of the code. In this version, the location in the
code, in which the colors are defined is clearly visible. Changing of
the colors is much easier than in the previous version where to change
the colors you would have to modify this segment of code:

```
make-hsl(
   lerp(120, 0, scale),
   90,
   45
) -> color
```

From here it isn't clear which arguments of the `lerp` meta-node
correspond to the within budget color and the exceeded budget
color. Someone who isn't familiar with the color interpolation logic
might not know what `lerp`, and may accidentally introduce a
bug. Furthermore the new version allows the two colors to have
different saturation and luminance components.

## Application Preferences Interface

Whilst it is easy to change the colors by modifying the code directly,
wouldn't be nice if the colors can be changed directly from the
application itself. This may seem like a lot of work requiring an
infrastructural change to our application. Luckily with Tridash this
can be accomplished easily without modifying the remainder of the
code.

Let's first design the UI. We'll create three sliders, hue, saturation
and luminance, for both the "Within Budget" and "Budget Exceeded"
colors:

 - Add an `input` element with `type="range"` for the three components
   of the two colors. This will create a slider widget.

 - For the hue components set the attributes `min="0"` and
   `max="360"`, as hue values are angles in the range `[0, 360]`

 - For the saturation and luminance components set the attributes:
   `min="0"` and `max="100"`, as saturation and luminance values are
   percentages.

Now we need to bind the sliders to the color components. This can by
binding to the `value` attribute of the sliders using inline
bindings. For example, this will bind the hue slider to the hue
component of the "Within budget" color:

```html
<input type="range" min="0" max="360" value="<% int(in-budget-color.hue) %>">
```

The value of the slider is bound to `int(in-budget-color.hue)` in
order to convert its value to an integer.

This interface is enough to allow us to change the colors directly
from the application, however its missing a preview of the
colors. Let's add another two elements and bind their background
colors to the "Within Budget" and "Budget Exceeded" colors.

Add the following two elements somewhere:

```html
<div style="display: inline-block; width: 2em; height: 2em; vertical-align: middle" id="in-budget-preview"></div>
```

```html
<div style="display: inline-block; width: 2em; height: 2em; vertical-align: middle" id="out-budget-preview"></div>
```

The `display: inline-block` style attribute simply sets the element to
be displayed as a fixed size block inline with text. `width` and
`height` set the size of the block and `vertical-align: middle`
centers the element vertically on the line of text.

Bindings to individual style attributes cannot be established inline,
and thus the elements are given ID's in order to establish the
bindings explicitly:

Add the following to the Tridash script tag

```
make-hsl(in-budget-color) -> self.in-budget-preview.style.backgroundColor
make-hsl(out-budget-color) -> self.out-budget-preview.style.backgroundColor
```

This simply binds the "Within Budget" color to the `backgroundColor`
style attribute (which controls the background color) of the
`in-budget-preview` element, and likewise the "Budget Exceeded" color
is bound to the `backgroundColor` attribute of the `out-budget-color`
element. The `make-hsl` meta-node is used to convert the dictionary of
components to a CSS HSL color string.

The following is the full Preferences UI code (excluding the explicit bindings):

```html
<details>
  <summary>Preferences</summary>
  <div>
    <strong>Within Budget Color: <div style="display: inline-block; width: 2em; height: 2em; vertical-align: middle" id="in-budget-preview"></div></strong>
    <p>Hue: <input id="in-budget-hue" type="range" min="0" max="360" value="<% int(in-budget-color.hue) %>" /></p>
    <p>Saturation: <input id="in-budget-saturation" type="range" min="0" max="100" value="<% int(in-budget-color.saturation) %>" /></p>
    <p>Luminance: <input id="in-budget-luminance" type="range" min="0" max="100" value="<% int(in-budget-color.luminance) %>" /></p>
  </div>
  <div>
    <strong>Budget Exceeded Color: <div style="display: inline-block; width: 2em; height: 2em; vertical-align: middle" id="out-budget-preview"></div></strong>
    <p>Hue: <input id="out-budget-hue" type="range" min="0" max="360" value="<% int(out-budget-color.hue) %>"></p>
    <p>Saturation: <input id="out-budget-saturation" type="range" min="0" max="100" value="<% int(out-budget-color.saturation) %>"></p>
    <p>Luminance: <input id="out-budget-luminance" type="range" min="0" max="100" value="<% int(out-budget-color.luminance) %>"></p>
  </div>
</details>
```

_The `details` element simply allows the user to show and hide the
preferences by clicking on the triangle next to "Preferences"_

### Let's try it out

Build and run the application. Initially you'll see the default green
and blue colors in the preview boxes with the position of the sliders
corresponding to the color components.

![Snapshot of initial state of application showing color preview boxes
colored and color component sliders.](img/tutorial7/snap2.png)

Now try changing some of the color components. Also try this while the
total sum is between 0 and the budget in order to demonstrate the
color interpolation is performed after each change.

![Snapshot showing changes in color of "total" and color preview
boxes.](img/tutorial7/snap3.png)

### Attributes

You have probably noticed a rather annoying aspect of this
interface. The colors are not updated while you are dragging the
sliders but only after you release the sliders. This is analogous to
the expense input fields: the total is only updated after you've
pressed enter or keyboard focus leaves the field, rather than being
updated after each keystroke.

For the expense input fields this is appropriate behaviour, however
for the sliders it is desirable that the colors are updated while
changing the value of the sliders. For this to be achieved the
`urgent` attribute of the nodes, referencing the value attributes of
the sliders, has to be set to true &mdash; `1`.

Attributes are simply arbitrary key-value pairs associated with each
node, which control certain properties of the node. Attributes are set
using the special `:attribute` declaration which has the following
syntax:

```
:attribute(node, attribute, value)
```

where `node` can be any node identifier including a functor node.

**Note:** The node identifier in an `:attribute` declaration does not
count as a reference and thus the node will not be created
automatically. If `node` does not name any node, a semantic error is
signalled. `:attribute` declarations have to follow a declaration
containing `node`, the simplest of which is `node`.

The `urgent` attribute of HTML nodes controls whether the node's value
is updated at each change in the element or only after changes are
committed by the user.

To set the `urgent` attribute of the sliders, first give each slider
an ID so that it can be referenced from Tridash code. Let's give the
following id's to the sliders:

  - `in-budget-hue` - Within budget hue.
  - `in-budget-saturation` - Within budget saturation.
  - `in-budget-luminance` - Within budget luminance.
  - `out-budget-hue` - Budget exceeded hue.
  - `out-budget-saturation` - Budget exceeded saturation.
  - `out-budget-luminance` - Budget exceeded luminance.

Add the following Tridash `script` tag after the sliders:

```html
<script language="tridash">
  :attribute(self.in-budget-hue.value, urgent, 1)
  :attribute(self.in-budget-saturation.value, urgent, 1)
  :attribute(self.in-budget-luminance.value, urgent, 1)

  :attribute(self.out-budget-hue.value, urgent, 1)
  :attribute(self.out-budget-saturation.value, urgent, 1)
  :attribute(self.out-budget-luminance.value, urgent, 1)
</script>
```

**Note**: This has to be added in a script tag after the sliders as
the `:attribute` declaration does not create a node if it does not
already exist, and HTML nodes are only created after the HTML elements
have been processed. Alternatively you can place the entire
application source in a script tag below the file, or declare the
nodes prior to the attribute declarations as follows:

```
self.in-budget-hue.value
self.in-budget-saturation.value
....
```

Try it out, the colors will now update while the sliders are being
dragged.

## Referencing Global Nodes

The `..` operator allows us to reference the first node, found by
searching up the scope of the meta-node, which is non-local to the
meta-node body. However sometimes we would explicitly like to
reference a node defined at the global scope. This can be achieved by
"using" the global module in the meta-node.

You'll learn about modules in the next tutorial but for now all you
need to know is that the module is set using a `:module(module-name)`
declaration. All node declarations following the `:module` declaration
will be declared inside the module `module-name`. The `:use(module)`
declaration allows nodes in `module` to be referenced from the module
in which the declaration occurs. Node `x` in module `module` can be
referenced, following the `:use` declaration as a subnode of `module`:
`module.x`.

You can now reference a global node from within a meta-node with the
following:

```
:module(mod)

# The node
x

meta-node1(x):
   meta-node2(y):
      :use(mod)

	  # Reference global x
	  mod.x
```

## Summary

In this tutorial you learned how to reference nodes declared outside a
meta-node from within the body of the meta-node. Changes in the values
of the referenced nodes result in a re-evaluation of all expressions
with the meta-node as an operator. In essence outer-node references
can be thought of as hidden arguments.

We used outer-node references to store our color preferences in global
nodes, which are referenced from within the `compute-color` meta-node
which is responsible for computing the interpolated colour. Further on
you learned about node attributes and how the `urgent` attribute
influences which changes in HTML nodes are propagated.

***

Next: [Tutorial 8: Modules and Organization](tutorial-8)
