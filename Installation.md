# Installation

## Binaries

Prebuilt binaries are available for x86_64 Linux and Mac OS X/macOS at
<https://github.com/alex-gutev/tridash/releases/latest>.

1. Download the tarball for your operating system:
   - `linux_x86_64.tar.gz` for Linux
   - `darwin_x86_64.tar.gz` for Mac OS X/macOS.

2. Unpack the tarball to a directory of your choice.

3. Navigate to the directory, where the tarball was unpacked, in the
   terminal.

4. Run `sudo ./install.sh`. This will install the `tridashc`
   executable and its related files in the `/usr/local` prefix.

To uninstall navigate to the directory where the tarball was unpacked
and run `sudo ./uninstall.sh`.

_Once Tridash is installed, the directory to which the tarball was
unpacked can be removed._

## Building from source

The following build instructions are for Unix-like systems (Linux and
Mac Os X/macOS) only. Build instructions specifically for windows will
follow. For now use [Cygwin](https://www.cygwin.com) or
[MinGW](http://www.mingw.org) to build on Windows.

### Perequisites

1. A Common Lisp compiler is required to build the
   source. [SBCL](www.sbcl.org) and [CCL](ccl.clozure.com) are
   supported, however other Common Lisp implementations may work as
   well.

2. [Quicklisp](www.quicklisp.org) is required to download the
   dependencies.

### Building

1. Clone the github repository to your system:

   ```sh
   git clone https://github.com/alex-gutev/tridash.git
   ```

2. Navigate to the directory where you cloned the repository and run:

   ```sh
   make
   ```

   This builds the Tridash compiler executable, to `build/tridashc`
   using the SBCL compiler. If you'd like to use a different Common
   Lisp compiler or `sbcl` is not in your `PATH` environment variable
   run:

   ```sh
   make LISP=<path-to-lisp>
   ```

   where `<path-to-lisp>` is replaced with the path to the Common Lisp
   compiler.

3. To install the Tridash compiler to the `/usr/local` prefix run:

	```sh
	sudo make install
	```

	To install the Tridash compiler at another prefix,
    `PREFIX=<prefix>` has to be appended to the `make` command in step
    2, and step 3 has to be run as follows:

	```sh
	sudo make PREFIX=<prefix> install
	```

	_The prefix has to be set at the compilation step since, the
    module search paths and the runtime library path is embedded in
    the executable_.

### Uninstall

The Tridash compiler can be removed from your system by running the
following command in the directory where the repository was cloned:

```sh
sudo make uninstall
```

If the compiler was installed at a different prefix, run the following
command:

```sh
sudo make PREFIX=<prefix> uninstall
```

where `<prefix>` is the prefix to which the compiler was installed.
