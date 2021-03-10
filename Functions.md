A function declaration binds an identifier, the function name, to a function.  
A function's signatures could declare a return type `void` or declare no return type.  
If the function's signature declares result parameters, the function body's statement list must end in a return statement.  
```
func IndexRune(s string, r char) -> int {
    return 0;
}
```
This functions are the same.
```
func IndexRune(s string, r char) -> void {
    return 0;
}

func IndexRune(s string, r char) {
    return 0;
}
```

## Variadic arguments
You can take an "infinite" amount of arguments with `...` as type.  
That parameter is represented as an array of arguments.
```
func Print(msg: string, args: ...) {
   print(args[0], typeof(args[0]));
}
```
You can specify multiples types.
```
func Print(msg: string, args1: ...int32, args1 : ...string) {
   print(args[0], typeof(args[0]));
}
```
And if needed you can break down an array
```
array1 : []int32 = {2, -4};
array2 : []uint32 = {4, 8};
Print("message", array1... , array2...);
```
## Using arguments as namespaces
You can also use the keyword `using` for parameters so you can omit typing their names.
```
prot Vec3 {
    x : float32
    y : float32
    z : float32
}
func Foo(obj: *Vec3) {
   using obj;
   print(x);
   print(y);
   print(z);
}
```
## Error handling
For error handling you can return a second parameter of the _built-in_ type `error`.  
```
// Success error: default error return.
prot error {
   code: int64 = 0;
   message: string = "";
   custom_data: *$T = null;
}
```
Example void return
```
func Foo(obj: *Vec3) -> void, error {
   using obj;
   print(x);
   print(y);
   print(z);
   if (x > 0.0f) {
      err: error;
      err.code = -1:
      err.message = "X cant be grater than 0.0";
      return error;
   }
}
```
Example type return
```
func Foo(count: int32) -> $T, error {
   if (count < 0) {
      err: error;
      err.code = -1:
      err.message = "count cant be less than 0.0";
      return error;
   }
   return $T();
}
```

Example of use
```
x: $T, err: error =  Foo(0);
if (err.code != 0) {
   print(err.message);
   exit(err.code);
}
```
