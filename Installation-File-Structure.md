# Unix Overview

Nutmeg installs to 2 locations:

* $NUTMEG_HOME: Almost all files are installed under $NUTMEG_HOME/libexec/nutmeg. This is chosen so that $NUTMEG_HOME could be a clean location such as `/opt/nutmeg` or a well-known location such as `/usr/local` without causing disruption.

* $EXEC_DIR: But a couple of very small stub files are put into a directory that should be on the $PATH e.g. `/usr/local/bin` or `~/bin`.

# Detailed structure

* $NUTMEG_HOME/libexec/nutmeg/compiler - contains the published Python 'nutmeg' application.
* $NUTMEG_HOME/libexec/nutmeg/runner - contains the published C# runtime engine, which is what `nutmeg run` invokes.