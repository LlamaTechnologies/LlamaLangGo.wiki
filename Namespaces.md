A namespace is a named and possibly empty sequence of declarations within matching brace brackets.  
All declarations are nested so to refer to them we should use the `.` (dot) operator.  
```
namespace MyNamespace {
   x : int;
}

func useX() -> void {
   print(MyNamespace.x);
}
```

To use the content of a namespace without specifying use the keyword: `using`
func useX() -> void {
   using MyNamespace;
   print(x);
}
```