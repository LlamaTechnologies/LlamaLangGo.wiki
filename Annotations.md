Annotations are custom properties you add to a variable, field, parameter, prototype, function, method or other annotations to identify them from others using reflection.  
They are declared with a `annot` keyword.  

```
annot MyAnnotation {
   value : string;
   x : int;
}
```

Use example
```
@MyAnnotation(x = 42, value = "hello")
prot MyProt {
   ...
}
```

## Compiler Note
They are stored/treated as code information not as prototypes.