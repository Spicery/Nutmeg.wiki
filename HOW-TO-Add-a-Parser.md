The Nutmeg compiler can compile a variety of files into the final program-bundle. It uses the file-extension to select a parser, whose job it is to generate a codetree. This gives us the ability to add special purpose mini-languages, or simply ingest file objects into the bundle, or even create  entirely new front-end languages for Nutmeg. In this how-to, we show how to add a parser for CSV ([comma-separated value](https://tools.ietf.org/html/rfc4180)) files.

**The Goal**

When we have done this how-to, we will be able to compile CSV files into the program-bundle using the nutmegc command. At runtime this will make a variable available, with the same name as the CSV file, that contains a list of list of strings.

For example, the following command will add a variable `data` to the `myprog.bundle` file that has type `List<List<String>>` and an immutable* value.
```
% nutmegc myprog.bundle data.csv myprog.nutmeg
```

**Top Level**

At the top-level, a Nutmeg parser is a Python function that will take a readable [text-file object](https://docs.python.org/3/glossary.html#term-file-object) and returns a code-tree iterator. Loosely speaking:
```
type NutmegParser = TextFileObject -> Iterator<CodeTree>
```
This function is then installed into the Nutmeg system using the [decorator](https://docs.python.org/3/glossary.html#term-decorator) `@NutmegParserExtension(REGEX_STRING)`, where the supplied regex is used to match the filename. This decorator can be loaded from the module `nutmeg_extensions`. The code that defines the extension also needs to be imported into the main-program of the nutmeg compiler, which is `launcher.py`.

So our running CSV example will start with a CSV-parser file called (say) 'csv_nutmeg_parser.py` which defines a function csv_nutmeg_parser like this:
```
from nutmeg_extensions import NutmegParserExtension
...
@NutmegParserExtension('.csv$')
def csv_nutmeg_parser( file_object ):
   ...code returning codetree iterator...
```
And we need to edit `launcher.py` to import this file. We don't need to do anything more than import the file because the decorator links the function into the necessary tables.
```
import csv_nutmeg_parser
```




