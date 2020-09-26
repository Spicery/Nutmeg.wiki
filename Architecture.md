## Compiler and Runner

The implementation of Nutmeg has two parts: the compiler and the runner. The compiler's job is to take a bunch of source files and create an executable object, which we call the bundle file. The bundle-file is actually a SQLITE database who tables contain a lot of (indexed) JSON text that encode a program. The runner loads the program from the bundle file and then executes the program.

![Figure showing top level pipeline](architecture.png)

## The Compiler

The compiler orchestrates a sequence of [filter-like components](Components-of-the-Compiler) such as parser, resolver and code-generator. The chain of components starts with the contents of a single file, transform it and then pass it along to the next component, and so on until the final component. The final component has the responsibility of stuffing the contents into the bundle-file.

For the purposes of development, we can actually invoke the components separately. For example we can parse the expression 'x + 1' like this:
```
% echo 'x + 1' | nutmeg parse
{
    "arguments": {
        "body": [
            {
                "kind": "id",
                "name": "x",
                "reftype": "get"
            },
            {
                "kind": "int",
                "value": "1"
            }
        ],
        "kind": "seq"
    },
    "kind": "syscall",
    "name": "+"
}
```

The full pipeline is illustrated in the next picture, which gives snapshots of the intermediate stages.

![Full pipeline of compiler components](pipeline1.png)



## The Runner

