# Hello Node

This is the first tutorial serving as an introduction to the Tridash
language.

## Nodes

A Tridash program is made up of a number of components called nodes
which hold a particular value, referred to as the node's state, at a
given moment in time. Node's are loosely analogous to variables in
other languages.

Nodes are created the first time they are referenced. Most nodes are
explicitly referenced by their identifiers, which consists of any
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
the value of another node.

The binding established in the above example is one-way, since data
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
operator are mandatory since `a->b` is interpreted as a node
identifier.

## First Application

In this tutorial we will build a simple application which asks for the
user's name and displays the message "Hello " followed by the name.

This tutorial makes use of the JavaScript backend and HTML for the
user interface.

We'll start off by creating an HTML file, called `hello-ui.html`, with
the following contents:

```html
<!doctype html>
<html>
    <head>
        <title>Hello Node</title>
        <script language="tridash">
          input-name.value -> name
          name -> span-name.textContent
        </script>
    </head>
    <body>
        <h1>Tutorial 1: Hello Node</h1>
        <label>Enter your name: <input id="input-name"/></label>
        <p>Hello <span id="span-name"></span></p>
    </body>
</html>
```

Most of the file is HTML boilerplate, the interesting part is within
the tridash `script` tag. Script tags with the language attribute
equal to `tridash` are interpreted as Tridash code.

The Tridash code consists of two explicit binding
declarations. Declarations are separated by a line break or a
semicolon `;`.

```
input-name.value -> name
name -> span-name.textContent
```

The first declaration binds the `input-name.value` node to the `name`
node.

The node `input-node` is a special node that references the `input`
element, further in the file, since its node identifier matches the ID
of the element.

The `.` operator is a special operator for referencing subnodes of
nodes, these will be explained in detail later. The subnode identifier
is the identifier which appears to the right of the operator. When a
subnode of a node, that references an HTML element, is referenced, the
HTML attribute, of the element, with the same name as the subnode
identifier is referenced.

Thus the node `input-name.value` references the `value` attribute of
the HTML element with ID `input-name`. This node is bound to the node
`name`, which is an ordinary node since there is no HTML element with
the ID `name`. The result of the binding is that whenever the value of
`input-name.value` changes, the value of `name` is set to it. In other
words, whenever text is entered into the input element, the value of
`name` is automatically updated to the text entered.

In the second declaration, the `name` node is bound to the
`span-name.textContent` node. `span-name` is yet another special node
which references a `span` element with ID `span-name`, further down
the file. Thus `span-name.textContent` references the `textContent`
attribute of the `span` element i.e. the content of the `span`
element. The result of this binding is that whenever the value of the
`name` node changes, its value is displayed in the content of the
`span` element. As mentioned earlier, the value of the `name` node is
set to the value of the text entered in the `input` element thus, the
value entered in the `input` element is displayed in the `span`
element.

The application we've just written, simply prompts the user for
his/her name and displays "Hello " followed by the user's name
directly below the prompt. Let's try it out to see if it works.

**Note:** Node's referencing HTML elements can have any identifier, as
long as it matches the ID of an HTML element, not just an identifier
which has the element's tag name as a prefix. The prefixes `input-`
and `span-` were only added for clarity.

### Building

Create a file `build.yml` with the following contents:

```yaml
hello-node:
  sources:
    - path: hello-ui.html
      node-name: ui

  output:
    path: hello.html
    backend: javascript
    type: html
    main-ui: ui
```

This is the build configuration file, which specifies the source files
making up the application and the build options in YAML syntax _(see
<https://yaml.org> for details of YAML syntax)_. Initially, this may
seem like a lot for a simple application however for larger
applications it is simpler than having to specify everything at the
command line. _Currently building entirely via the command line
without a build configuration file is not supported yet._

#### Build Configuration File

_This section explains the contents of the build configuration
file. If you'd like to simply build and run the example, skip to
[Build Command](#build-command)._

The configuration file consists of one mapping with one key-value
pair, where the key is an arbitrary string, for now simply use the
application name, and the value is a mapping containing the build
options.

The value corresponding to the `sources` key is a list of the source
files making up the application, where each item is either a string
identifying the path to the file or is a mapping containing options
specific to the file with the path specified under the path
key. Paths may be specified relative to the build configuration file.

In this example there is one source file `hello-ui.html` with one
option `node-name` set to `ui`. The `node-name` option is the name of
the node, in this case `ui`, by which the HTML file can be referenced
later on.

The value corresponding to the `output` key is a mapping containing
options used in generating the final output file. The `path` option is
the path to the output file to create, in this case `hello.html`. As
with the sources paths, this path may be specified relative to the
build configuration file. The `backend` option identifies the backend
to use, currently there is only one backend `javascript`. The `type`
option identifies the type of output file to generate. For this
example it is set to `html` which will create an HTML file with the
`main-ui` option identifying which HTML source file to use in
generating the output HTML file. In this example it is set `ui` which
is the `node-name` identifier given to the HTML file in the `sources`
list. If the `type` and `node-name` options are omitted a raw
JavaScript file, containing the compiled node definitions, is created
instead.

#### Build Command

To build the example run the following command in the directory of the
`build.yml` file:

```sh
tridashc build.yml
```

If all went well a `hello.html` file should have been created in the
same directory.

### Running The Application

Open the `hello.html` file in a web-browser with JavaScript
enabled. You should see something similar to the following:

![Initial snapshot of application showing name prompt.](img/tutorial1/snap1.png)

Try entering some text in the text field, _and hit enter afterwards_:

![Snapshot after entering some text in the text field. The message
"Hello " followed by the text entered is displayed below the
prompt.](img/tutorial1/snap2.png)

Notice that the text entered appears next to the "Hello " message
underneath the text field. This is due to the binding of the text
field to the `name` node and the binding of the `name` node to the
contents of the `span` element placed adjacent to the "Hello " text.

Now try changing the text entered in the text field:

![Snapshot after changing the text entered, showing that the message
beneath the prompt updates to the new text
entered.](img/tutorial1/snap3.png)

The text next to "Hello " changes to match the contents of the text
field. This demonstrates the automatic updating of the a node's state
when the state of its dependent nodes, the nodes to which it is bound,
changes.

When the state (the contents) of the text field changes, the state of
the `name` node is updated to the text entered in the field, and the
state of `span` element is updated to match the state of the `name`
node.

## Inline Node Declarations

The above example can be implemented more succinctly by specifying the
bindings inline.

```html
<!doctype html>
<html>
    <head>
        <title>Hello Node</title>
    </head>
    <body>
        <h1>Tutorial 1: Hello Node</h1>
        <label>Enter your name: <input value="<% name %>"/></label>
        <p>Hello <% name %></p>
    </body>
</html>
```

Inline node declarations are placed between the `<%` and `%>`
delimiters. If placed within an attribute of an element, an implicit
two-way binding is established between the element's attribute and the
node, appearing in the declaration. If placed within the contents of
an HTML element, an HTML tag is placed, in the location of the node
declaration, which is implicitly bound to the node appearing within
the declaration.

With inline node declarations it is not necessary to give the HTML
elements unique ID's unless they will be referred to within Tridash
code. In the above example they have been omitted.

***

Next: [Tutorial 2: Functional Bindings](tutorial-2)
