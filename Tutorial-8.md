# Modules and Organization

Let's face it, cramming the entire application code inside a single
HTML file is becoming unwieldy. Ideally the HTML file should only
contain the binding declarations which directly involve the HTML
elements in the file. The core application logic should be separated
from the presentation logic.

## Multiple Source Files

We can of course split up the application into multiple source files,
with the extension `trd` for Tridash.

Let's extract the utility meta-nodes in a file called: `util.trd`

```
:import(core)

# Utility Meta-nodes

lerp(a, b, alpha) : a + alpha * (b - a)

clamp(x, min, max) :
    case (
        x < min : min,
        x > max : max,
        x
    )


Color(h, s, l) : {
    h -> self.hue
    s -> self.saturation
    l -> self.luminance
}

lerp-color(c1, c2, alpha) : {
    Color(
        lerp(c1.hue, c2.hue, alpha),
        lerp(c1.saturation, c2.saturation, alpha),
        lerp(c1.luminance, c2.luminance, alpha)
    )
}

make-hsl(c) :
    "hsl(" + c.hue + "," + c.saturation + "%," + c.luminance + "%)"
```

Let's also extract the application logic into another file called `app.trd`:

```
# Application Logic

validate(x) : {
    parse-int(x) -> parse-x
    parse-x.value -> self.value
    parse-x.fail or parse-x.value < 0 -> self.fail
}

compute-color(total, budget) : {
    clamp((total + 1) / (budget + 1), 0, 1) -> scale
    make-hsl(lerp-color(..(in-budget-color), ..(out-budget-color), scale))
}

food + electricity + water -> total

compute-color(total, budget) -> color


# Parsing Input

validate(in-budget) -> parse-budget
validate(in-food) -> parse-food
validate(in-electricity) -> parse-electricity
validate(in-water) -> parse-water

parse-budget ?-> budget
parse-food ?-> food
parse-electricity ?-> electricity
parse-water ?-> water


# Error handling

parse-budget.fail |- error-message -> error-budget
parse-food.fail |- error-message -> error-food
parse-water.fail |- error-message -> error-water
parse-electricity.fail |- error-message -> error-electricity
```

This leaves only the setting of the initial values for the budget and
expenses, the colours and the error message in the `ui.html`.

Now we need to add these sources to the build configuration file. If
we building using the command line directly, we'd simply list
`util.trd` and `app.trd` in the compile command.

```yaml
sources:
  - util.trd
  - app.trd
  - path: ui.html
    node-name: ui

output:
  path: app.html
  type: html
  main-ui: ui
```

We've added `util.trd` and `app.trd` to the `sources` list. Since
there are no source specific options we've simply listed the paths to
the files.

## Modules In-Depth

Whilst this is a significantly clean up, it would be even better if we
could group the nodes into different namespaces based on their
purpose, for example "utilities", "application logic" and "ui". This
would allows us to use only the nodes, from the "utilities" namespace,
in the "application logic" namespace, without having the rest of
"utilities" nodes clash (i.e. have the same identifiers) with the
"application logic" nodes. Whilst in this application there is no
clash, keeping the nodes in separate namespaces allows us to use the
same `util.trd` file in another application without the fear that some
node is going to clash with other nodes in the application.

Modules are means of separating nodes into different namespaces. A
module is a namespace in which nodes are contained. A node with
identifier `x` in module `mod1` is a distinct node from the node `x`
in `mod2`, even though the two nodes have the same identifiers.

_We've already made use of a builtin module, the `core` module which
contains the `int`, `real`, `parse-real`, `parse-int` meta-nodes, all
the arithmetic operators and the comparison operators._

### Creating Modules

Modules are created with the `:module` operator which has the
following syntax:

```
:module(module-name)
```

This indicates that all node references, in the declarations following
the `:module` declaration, will occur in the module with identifier
`module-name`. Remember that nodes are created the first time they are
referenced, thus if a node is referenced which is not in the module,
it is created and added to the module.

**Example:**

```
:module(mod1)
x -> node1

:module(mod2)
x -> node2
```

The first reference to the node `x` occurs in module `mod1` thus a
node `x` is added to `mod1`. The second referenced occurs in module
`mod2` thus the node is added to `mod2`. The two nodes `x` are
distinct even though they share the same identifiers.

If no module is specified the node references occur in a nameless
`init` module. The current module is reset to the `init` module prior
to processing each source file.

**Note:** Module identifiers are distinct from node identifiers, thus
a node `mod` will not clash with a module `mod` unless the module is
added as a symbol to the module containing the node `mod`. _More on
this in the next section_.

### Using Modules

This is great but it is of little use if you can't reference a node
that is declared in a different module from the module in which the
reference occurs.

The `:use` operator allows nodes in a module to be referenced as a
subnodes of the module identifier.

```
:use(mod1)
```

This adds the symbol `mod1` to the module in which the declaration
occurs. Then you can reference a node `x` in `mod1` as a subnode of
`mod1`, `mod1.x`. In effect you can think of the `:use` operator as
adding the module as a node to the current module however the values
of modules cannot be referenced, and you cannot bind a module to a
node.

**Note:** This is also true for meta-nodes. To use a meta-node `f`
declared in `mod1`, simply reference it as a subnode of `mod1`:
`mod1.f(a, b)`.

This greatly increases the functionality of modules however sometimes
it may become annoying to have to type out the full name of the module
over and over again, for each node referenced. You can try keeping the
module names short however then you risk name collisions. The `:alias`
operator allows you to control the symbol that is created in the
current module, with which nodes in the module can be referenced.

```
:alias(mod1, m)
```

This adds the symbol `m`, with which nodes in `mod1` can be
referenced. Nodes in `mod1` can then be referenced as subnodes of `m`.

**Note:** Both `:use` and `:alias` will signal a semantic error if the
symbol, with which the module is referenced, already names a node in
the current module.

### Importing Nodes from Other Modules

Sometimes you would like to explicitly add a node in another module to
the current module, so that you don't have to reference it as a
subnode of the module. The `:import` operator allows you to do
this.

It has two forms:

 - A short form taking only the module as an argument, in which case
   all nodes exported from the module are added to the current module.

 - A long form in which the first argument is the module and the
   following arguments are the individual nodes to import from the
   module. Only the nodes listed are imported.

**Example:**

```
# Import all nodes from mod1
:import(mod1)

# Only import nodes x, y, z
:import(mod1, x, y, z)
```

It is important to note that the short form does not import all nodes
in the module, however all nodes exported from the module are imported
into the current module.

The long form allows you to choose which nodes are imported into the
current module. You can list any node in the module, not just an
exported node.

`:import` also has a side-effect in that if an imported node, whether
imported by the long or short form, is registered as an infix
operator, it can be also be used as an infix operator in declarations
occurring in the current module.

**Example:**

```
# @ is a meta-node that is registered as an infix operator
:import(mod1, @)

# It can be also be placed in infix position in the current module
x @ y
```

You cannot place a node in infix position if it is referenced as a
subnode of the module.

```
:use(mod1)

# The following will result in a compilation error as you cannot place a
# subnode in infix position.

x mod1.@ y

# Instead you have to write it in prefix notation:
mod1.@(x, y)
```

### Exporting Nodes

We mentioned that the short form of the `:import` operator imports all
nodes from the module. The `:export` operator is used to export nodes
from the current module.

```
:module(mod1)

# Exports nodes x, y and z from the current module
:export(x, y, z)
```

Importing mod1 by the short form, `:import(mod1)`, will import nodes
`x`, `y` and `z` (and other nodes listed in other `:export`
declarations) into the module.

`:export` can take any number of arguments and multiple `:export`
declarations will result in the nodes listed in each declaration being
exported.

### `:in` Operator

The `:in` operator references a node in another module, for which a
symbol has not been created in the current module using `:use` or
`:alias`.

The operator has the following syntax:

```
:in(module, node)
```

where `module` is the name of the `module`, as declared by the
`:module` operator, and `node` is the identifier in `module`.

## Adding Modularity to our application

Let's group the utility meta-nodes in their own `util` module. Add the
following declaration to the top of the `util.trd` file:

```
:module(util)
```

and add the following declaration to the bottom of the file to export
the meta-nodes from the module:

```
:export(lerp, clamp, Color, lerp-color, make-hsl)
```

Lets keep the main application logic in a `budget-app` module.

Add the following to the top of the `app.trd` file:

```
:module(budget-app)

:import(core)
:import(util)
```

**Note:** We have to import both the `core` module and `util` module.

It doesn't make sense to keep the UI in a separate module from the
application logic, as the UI is designed specifically for the
application, thus we'll add the HTML nodes to the `budget-app`
module. To do so we need to add `:module(budget-app)` to the top of
the Tridash code tag at the beginning of the `ui.html` file. There is
no need to import the `core` or `util` modules again, as they have
already been imported into the `budget-app` module, in the `app.trd`
file, provided this file appears before `ui.html` in the sources list.

This ensures that the HTML nodes processed in the file are added to
the `budget-app` module instead of the `init` module however the HTML
component node of the file, is still added to the `init`
module. Recall from [Tutorial 1](tutorial-1), that an HTML component
node is created for each HTML file processed, with the identifier of
the node given by the `node-name` source processing option. This does
not pose a problem, the application will compile at this point,
however in the interest of modularity let's add the HTML component
node to the `budget-app` module.

In order for the HTML component node to be created in a module other
than `init`, the `node-name` option has to be of the following form
`module.name`, where `module` is the module in which the node should
be created and `name` is the name of the node to create. The same
syntax applies in the `main-ui` output option.

Change the `build.yml` file to the following:

```yaml
sources:
  - util.trd
  - app.trd
  - path: ui.html
    node-name: budget-app.ui

output:
  path: app.html
  type: html
  main-ui: budget-app.ui
```

Build and run the application. You wont see any new features however
we've significantly improved the organization of the code.

## Infix Operators

_This section contains a detailed explanation of registering your own
infix operators. We will not being making any enhancements to the
budgeting application in this section._

### Precedence and Associativity Basics

Each module has an operator table, which contains the identifiers of
all nodes which can be placed in infix position as well as their
precedence and associativity. The precedence is a number which
controls the priority in which operands are grouped with their infix
operator, in an expression containing multiple different infix
operators. Higher numbers indicate greater precedence.

The multiplication `*` operator has a greater precedence (200), than
the addition `+` operator (100) thus arguments will be grouped with
the multiplication operator first and then the addition operator.

The following infix expression:

```
x + y * z
```

is parsed to the following expression in prefix notation:

```
+(x, *(y, z))
```

Notice that the `*` operator is grouped with the operands `x` and `y`
first, and then `x` and `*(y, z)` are grouped with the `+`
operator. This is due to `*` having a greater precedence than `+`.

To achieve the following grouping:

```
*(+(x, y), z)
```

you'll need to enclose `x + y` in parenthesis:

```
(x + y) * z
```

Associativity controls the grouping of operands in an expression
containing multiple instances of the same infix operator. The `+`
operator has left associativity:

Thus the following infix expression:

```
x + y + z
```

is parsed to the following expression in prefix notation:

```
+(+(x, y), z)
```

i.e. it is equivalent to

```
(x + y) + z
```

If the `+` operator were to have right associativity, the expression
would be parsed to the following:

```
`+(x, +(y, z))
```

Below is a table showing the precedence and associativity of some of
the builtin operators, _View the `core.trd` file in `<installation
prefix>/share/tridash/modules` to see the full list_:

| Operator | Precedence | Associativity |
| -------- | ---------- | ------------- |
| ->       |         10 | right         |
| or       |         20 | left          |
| and      |         25 | left          |
| +        |        100 | left          |
| -        |        100 | left          |
| *        |        200 | left          |
| /        |        200 | left          |


### Registering your own infix operators

Node identifiers can be registered as infix operators using the `:op`
operator.

```
:op(id, precedence, [left | right])
```

The first argument is the identifier. The second argument is the
operator precedence as a number and the final argument is the symbol
`left` or `right` for left or right associativity. If the third
argument is omitted it defaults to `left`.

This declaration adds an infix operator to the operator table of the
current module. In the declarations, following the `:op` declaration,x
`id` can be placed in infix position.

**Note:** `id` can be any valid identifier, not just an
identifier consisting only of special symbols. However, as a result a
space is mandatory in between the operator and its operands.

It is not checked whether `id` actually names an existing
node, however using it in infix position only makes sense if
`id` names a meta-node.

If the node with identifier `id` is imported into another module, its
entry in the operator table, of the module from which it is imported,
is copied into the operator table of the module into which it is
imported.

The precedence and associativity of existing operators can be changed,
using the `:op` operator however only the operator table of the
current module is changed even if the operator is an imported node.

## Summary

In this tutorial you learned how to organize your code into multiple
source files and modules.

Summary of the module operators:

  - `:module` - Create a module. Remaining declarations in file are
    processed in the new module.

  - `:use` - Add the module's name as a symbol to the current
    module. Nodes in the module can be referenced as a subnode of the
    module's name.

  - `:alias` - Same as `:use` however a symbol, which is different
    from the module name, can be specified for referencing nodes in
    the module.

  - `:import` - Import nodes from a module.

  - `:export` - Add nodes to exported nodes of current module.

  - `:in` - reference a node in another module for which there is no
    symbol in the current module.

Additionally you also learned the mechanics of infix operators and how
to register your own nodes as infix operators.

## What's Next?

These tutorials have covered most of the basic functionality of the
language. Tutorials covering advanced functionality will follow.

Tridash is still version 0.x software, and is far from complete. In
the next major release the following will be added:

   - Data Structures: lists, maps, etc.
   - Macro System
   - Higher-Order Meta-Nodes
   - Standard library containing math functions and other necessary
     functions for building real-world applications.
