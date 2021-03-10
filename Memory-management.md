LlamaLang let you manage the memory all by your self and it gives you tools such as the listed below:

## Pointers
Pointers are just uint64 values that the compiler lets you call or access the value it points to.  
Arrays are basically pointers that points to a contiguous chunk of memory.  
The way of declaring a pointer is using the `*` before the type.
```
x : *int32; // x is a pointer that points to a value of type int32
```
To get the value at what it points:
```
value : int32 = *x;
```
To get the memory location of a variable:
```
a : int32 = 42;
x : *int32 = ^a;
```
### Some useful things to know
These are the same. But the compiler wont let you get the value at what x points.
```
x : uint64;
y : *void; 
```
These are the same. But the compiler wont let you call x.
```
x : uint64;
y : func(); 
```
## Unions
Unions help you represent the same memory in different format. They use as long memory as the bigger type uses.
```
// both have the same value
union {
   x: uint64; // x is used to print the memory location of y function
   y : func(); // y is used to call x value.
}
```
## Stack
To use stack is a simple as declaring variables. The things is to use the stack dynamically because it could crash so you need to be sure you use little memory on it. I am thinking to whether allow dynamic stack allocation or don't.
 
## Heap
To use the heap use the function `new($$T: Type, constuctor_params: ...) -> *T` and to free the heap use the function `delete(_pointer_: *$T)`.