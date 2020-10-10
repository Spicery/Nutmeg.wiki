# Overview

In this developer-oriented article, we show how the `nutmegc` and `nutmeg` commands work together to compile and then run the very simple program `hello.nutmeg`. Here's the code for the program. Even though it is a simple program, the compiler has a lot of work to do :)
```
def hello():
    println( 'Hello, world!' )
enddef
```

# The Console-Commands

## The nutmegc command

The command for compiling this program is shown below, where `%` represents the command-line prompt for bash. 
```bash
% nutmegc -e hello -b hello.bundle hello.nutmeg
```
The option -e tells the compiler that the variable `hello` will be the entry point. The option -b instructs it to put the output in the file `hello.bundle`, which is Nutmeg's compiled format (and a [SQLITE](https://sqlite.org/) file under the hood.) The final argument is a list of files to compile into the bundle; in this case it is a single file called nutmeg.

This command is implemented via a bash-script that is installed on a folder on the default `${PATH}`. At the time of writing the default path for the script is `/usr/local/bin/nutmeg`. This script uses 'exec' to chain into the nutmeg "launcher", which is a native executable (produced using `pyinstaller`). Aside: These kind of executables produced by compiling Python code often have trouble with symlinks, which is why we indirect via a bash script rather than simply symlinking to the script.

The launcher is installed in Nutmeg's main installation folder. For the purposes of this article, this is referred to as `${NUTMEG_HOME}` and by default this is '/opt/nutmeg'. The actual location is buried in `/opt/nutmeg/libexec/nutmeg/compiler`- and this somewhat complicated looking path has been selected for compatibility with both Ubuntu Snap installs and RPM-style installs.

Here's what the script looks like. Note that the subcommand `compile` is passed through to the Python launcher; these subcommands tell the launcher what to do. In this case it is running the compiler.
```bash
#!/bin/bash
exec /opt/nutmeg/libexec/nutmeg/compiler/nutmeg compile $*
```

## The nutmeg command

The command for running the compiled program is:
```bash
% nutmeg hello.bundle
```
This command is also implemented by a bash-script. This script checks if the next argument is a subcommand for the compiler or not. If it is for the compiler, it uses `exec` to chain into the nutmeg launcher. In this case, there is not a compiler-subcommand and the script uses exec to chain into Nutmeg's runner. This is also a native executable under ${NUTMEG_HOME}.

Here's what the script looks like:
```bash
#!/bin/bash
case $1 in
    compile|parse|resolve|optimize|codegen|bundle|trace)
    exec /opt/nutmeg/libexec/nutmeg/compiler/nutmeg $*
    ;;
    *)
    exec /opt/nutmeg/libexec/nutmeg/runner/NutmegRunner $*
    ;;
esac
```

# Compilation

The nutmeg compiler invoked by `nutmegc` coordinates a pipeline of transformations, whose effect is to digest the source code and populate the bundle with the results. The transformations are:

  * Parser
  * Resolver
  * Optimizer
  * Code Generator
  * Bundler
  * Tracer

Each of these stages can be individually invoked and tested, so you can troubleshoot an individual stage without too much trouble. In addition to these stages the compiler (currently) inserts a copy of the compiled source into the bundle in the table SourceFiles, as shown in the image below.

![Screen capture of the SourceFiles table in hello.bundle](SourceFiles.png)







