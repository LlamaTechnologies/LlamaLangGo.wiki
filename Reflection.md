Reflection is the capability of the language to access code information at runtime.

## Reflection structure
There are two kinds of reflection access.
- Program level
- Specific

### Program Level
You can scan the whole program through the module name. This kind of reflection add the whole program info into the code footprint so it should be used wisely.
```
#module MyApp

#compiler-only
func AddAssertions() -> {
    globalScope : MyAppView = MyApp.getAllWithAnnotation(@MyAnnotation);
    foreach (function: var; globalScope.funcitons) {
        function.block.add("statement;");
    }
}

```

### Specific
You can directly access a type, function, variable annotations by their name.
```
foreach (method: var; MyType.methods) {
   println(method.name);
}
```

Visit these links for more information about [Reflection Types](Reflection-types) and [Annotations](Annotations).

## Code generation
There are two ways of generating code:
- [Generics](Generics)
- [Run directive](Run-directive)

The first is not reflective but the second one is.  
Using a function at compile time to read annotations or general reflection and generate code according to them is the most powerful way of generating code. [Example](#Program-Level)
## Compiler note
Save as little code information as possible.