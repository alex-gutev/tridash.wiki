# Hello Node

This is the first tutorial serving as an introduction to the Tridash
language.

Prior programming experience is not strictly necessary however would
be helpful.

The full source code for this tutorial and the following tutorials is
available at:

<https://github.com/alex-gutev/tridash-tutorials>

## Nodes

A Tridash program is made up of a number of components called nodes,
which are loosely analogous to variables in other languages. Each node
holds a particular value, at a given moment in time, which comprises
the node's state.

Nodes are created the first time they are referenced. Most nodes are
explicitly referenced by their identifiers, which can consist of any
sequence of alphanumeric characters excluding whitespace, parenthesis
`(` and `)`, braces `{` and `}`, quotes and the following special
characters: `;`, `,`, `.`, `#`. A node identifier must consist of at
least one non-digit character otherwise it is interpreted as a number.

The following are examples of valid node identifiers:

- `name`
- `full-name`
- `node1`
- `1node`


## Bindings

A node can be bound to another node in order to track changes to the
node's value. Bindings can be established explicitly using the `->`
operator, or implicitly (more on this in the next section).

Example:

```
a -> b
```

In the above example, a binding is established between node `a` and
node `b`. The result is that when the value of `a` changes, the value
of `b` is automatically updated to match the value of `a`. This kind
of binding is known as a simple binding, since a node is simply set to
the value of another node. Node `a` is referred to as a dependency
node of `b`, since `b`'s value depends on the value of `a` and `b` is
referred to as an observer node of `a` since it actively observes its
value.

The binding established in the example, above, is one-way, since data
flows only from `a` to `b` and not from `b` to `a`. This means that
the value of `b` is updated when the value of `a` changes however the
value of `a` is not updated when the value of `b` changes.

If a binding in the reverse direction is also established:

```
b -> a
```

the binding becomes a two-way binding and the value of each node is
updated when the value of the other node changes.

**Note:** The spaces between the node identifiers and the bind `->`
operator are mandatory since `a&#8209;>b` is interpreted as a single node
identifier.

## First Application

In this tutorial we will build a simple application which asks for the
user's name and displays a personalized "Hello: " message.

This tutorial targets the JavaScript backend and makes use of HTML for
the user interface.

_Some knowledge of the basics of HTML, i.e. what tags, elements and
attributes are, is necessary to complete this tutorial._

We'll start off by creating an HTML file, called `hello-ui.html`, with
the following contents:

```html
<!doctype html>
<html>
    <head>
        <title>Hello Node</title>
    </head>
    <body>
        <h1>Tutorial 1: Hello Node</h1>
        <label>Enter your name: <input id="input-name"/></label>
        <p>Hello <span id="span-name"></span></p>
    </body>
</html>

<?
 self.input-name.value -> name
 name -> self.span-name.textContent
?>
```

Most of the file is HTML boilerplate, the interesting part is within
the `<? .. ?>` tag. The content of this tag is interpreted as Tridash
code. Tridash code tags can be placed almost anywhere in the file,
we've just chosen to place it at the bottom.

The Tridash code consists of two explicit binding
declarations. Declarations are separated by a line break or a
semicolon `;`.

```
self.input-name.value -> name
name -> self.span-name.textContent
```

The first declaration binds the `self.input-name.value` node to the `name`
node.

The node `self.input-name` is a special node that references the
`input` element, with id `input-name`, further in the file. HTML
elements can be referenced from within Tridash code, in the same HTML
file, by `self.<id>` where `<id>` is the id of the
element.

The `.` operator is a special operator for referencing subnodes of
nodes, these will be explained in detail later. The subnode identifier
is the identifier which appears to the right of the operator. When a
subnode of a node, that references an HTML element, is referenced, the
HTML attribute, of the element, with the same name as the subnode
identifier is referenced. Referencing attributes of HTML elements,
from Tridash, allows the attributes to be bound to Tridash nodes.

The node `self.input-name.value`, which references the `value`
attribute of the HTML element with ID `input-name`, is bound to the
node `name`. Thus whenever the value of `input-name.value` changes,
the value of `name` is set to it. In other words, whenever text is
entered in the input element, the value of `name` is automatically set
to the text entered.

In the second declaration, the `name` node is bound to the
`self.span-name.textContent` node. `self.span-name` references the
HTML `span` element with ID `span-name`, further down the file, with
the node `self.span-name.textContent` referencing the `textContent`
attribute, i.e. the content, of the element. The result of this
binding is that whenever the value of the `name` node changes, its
value is displayed in the `span` element. As mentioned earlier, the
value of the `name` node is automatically set to the text entered in
the `input` element, thus the value entered in the `input` element is
displayed in the `span` element.

The application we've just written, simply prompts the user for
his/her name and displays "Hello " followed by the user's name
directly below the prompt. Let's try it out to see if it works.

### Building

Run the following command to build the application:

```sh
tridashc hello-ui.html : node-name=ui -o hello.html -p type=html -p main-ui=ui
```

That looks complicated, let's simplify it a bit.

The `tridashc` executable compiles one or more Tridash source files,
generating a single output file. The source files are simply listed,
after `tridashc`, in this case there is one source
`hello-ui.html`. The name of the output file is given by the `-o` or
`--output-file` option, in this case `hello.html`.

The syntax `: <option>=<value>` is used to set options which affect
how the last source file listed before the `:` is processed. Multiple
options can be set by separating the options with a comma `,`. In the
command, above, `: node-name=ui` sets the `node-name` option to `ui`
for the source file `hello-ui.html`. The `node-name` option sets the
identifier of the node, with which, the contents of the HTML file can
be referenced later. In effect a special HTML component node `ui` is
created, which serves to reference the HTML contents of the file.
_The `self` node, when occurring within an HTML, references the HTML
component node of the current file_.

The `-p option=value` command-line options sets various options
related to the compilation output. The first option `type`, sets the
type of output generated. In this case it is set to `html` in order to
generate an `html` file, with the generated JavaScript code embedded
in it. If the option is omitted, the output is simply a JavaScript
file containing only the raw generated code. The second option
`main-ui`, sets the name of the HTML component node, the contents of
which, become the contents of the output HTML file. In this case it is
set to `ui` which is the node name, given earlier in the `node-name`
option, of the HTML component node containing the contents of the
`hello-ui.html` file.

If all went well a `hello.html` file should have been created in the
same directory, after running the command.

### Running The Application

Open the `hello.html` file in a web-browser with JavaScript
enabled. You should see something similar to the following:

![Initial snapshot of application showing name prompt.](img/tutorial1/snap1.png)

Try entering some text in the text field, and press enter afterwards:

![Snapshot after entering "John" in the text field. The message "Hello
John" is displayed below the prompt.](img/tutorial1/snap2.png)

Notice that the text entered appears next to the "Hello " message
underneath the text field. This is due to the binding of the text
field to the `name` node and the binding of the `name` node to the
contents of the `span` element placed adjacent to the "Hello " text.

Now try changing the text entered in the text field:

![Snapshot after changing the text to "John Doe", showing that the
message beneath the prompt changes to "Hello John
Doe".](img/tutorial1/snap3.png)

The text next to "Hello " changes to match the contents of the text
field. This demonstrates the automatic updating of a node's state when
the state of its dependency nodes changes.

When the state (the contents) of the text field changes, the state of
the `name` node is updated to the text entered in the field, and the
state of `span` element is updated to match the state of the `name`
node.

## Inline Node Declarations

The above example can be implemented more succinctly by using implicit
bindings.

```html
<!doctype html>
<html>
    <head>
        <title>Hello Node</title>
    </head>
    <body>
        <h1>Tutorial 1: Hello Node</h1>
        <label>Enter your name: <input value="<?@ name ?>"/></label>
        <p>Hello <?@ name @></p>
    </body>
</html>
```

Implicit bindings between an HTML node and a Tridash node can be
established using the `<?@ declaration ?>` tag. This is similar to the
Tridash code tag, seen earlier, however an implicit binding is
established between the nodes appearing in the tag and the HTML node
in which the tag appears.

If the tag appears placed within an attribute of an element, an
implicit two-way binding is established between the element's
attribute and the node, appearing in the tag. If the tag appears
outside an attribute, an HTML element is created in its place, and a
binding is established between the node appearing in the tag, and the
content of the element (referenced as `textContent` from Tridash).

With implicit bindings it is not necessary to give the HTML elements
unique ID's unless they will be referenced from within Tridash
code. In the above example they have been omitted.

***

Next: [Tutorial 2: Functional Bindings](tutorial-2)
