# Welcome to LlamaLang language specification
LlamaLang is a general-purpose language designed with game programming in mind. Some of its properties include:
- Strong typed
- Reflection
- Run functions at compile time
- Simple syntax
- Enforce data oriented programming
- Fast runtime
- Fast compilation
- Avoid out of order global initialization
- Bounds checking


## Hello world
```
#module MyExecutableName

#main
func mainFunction(argc: int, argv: []string) -> int {
    PrintLn("Hello world");
    return 0;
}
```