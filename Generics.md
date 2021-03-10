Generics are a way to tell the compiler the value is any type but giving it temporary name.  
They are declared with `$`:  
```
// a, b and the return type are of the same type but does not matter what type.
func GenericSum(a: $T, b: $T) -> $T {
    return a + b;
}
```
## compiler notes:
The compiler will generate code, as many functions of this template as different types are using this function.  
For example if I call the above function with int32 and then with uint32 the compiler generate 2 functions with the signature with int32 and the other with uint32.