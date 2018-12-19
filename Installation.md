# Installation

## Building from source

The following build instructions are for Unix-like systems (Linux and
Mac Os X/macOS) only. Build instructions specifically for windows will
follow. For now use [Cygwin](https://www.cygwin.com) or
[MinGW](http://www.mingw.org) to build on Windows.

1. Install a Common Lisp compiler, [SBCL](www.sbcl.org)
   and [CCL](ccl.clozure.com) are supported.

2. Download and install [quicklisp](www.quicklisp.org).

2. Clone the github repository to your system:

   ```sh
   git clone https://github.com/alex-gutev/tridash.git
   ```

3. Navigate to the directory where you cloned the repository and run:

   ```sh
   make all
   ```

   This builds the Tridash compiler executable, to `build/tridashc`
   using the SBCL compiler. If you'd like to use a different Common
   Lisp compiler or `sbcl` is not in your `PATH` environment variable
   run:

   ```sh
   make LISP=<path-to-lisp> all
   ```

   where `<path-to-lisp>` is replaced with the path to the Common Lisp
   compiler.

4. To install the Tridash compiler to the `/usr/local` prefix run:

	```sh
	sudo make install
	```

	This copies the `tridashc` executable to `/usr/local/bin/` and
    copies the core tridash modules to
    `/usr/local/lib/tridash/modules`.

	_Other prefixes are not yet supported_.

### Uninstall

The Tridash compiler can be removed from your system by running the
following command in the directory where the repository was cloned:

```sh
sudo make uninstall
```
