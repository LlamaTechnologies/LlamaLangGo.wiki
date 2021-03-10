An array is a contiguous chunk of memory and a numbered sequence of elements of a single type, called the element type.  
The number of elements is called the length of the array and is never negative nor can be changed.

```
identifier : [unsigned integer] _type
```

The length is part of the array's type; it must evaluate to a non-negative constant representable by a value of type uint64.  
The length of array a can be discovered using the _built-in_ function `len`.  
The elements can be addressed by integer indices 0 through `len(a)-1`.  
Array types are always one-dimensional but may be composed to form multi-dimensional types.

```
array     : [8]byte;               // An array holding elements of type byte
arrayLen  : var   = len(array);    // Evaluates to 1 * 8
arrayInt  : [6]int;                // An array holding elements of type int
arrayILen : var   = len(arrayInt)  // Evaluates to 4 * 6
```

## Note
Array is a complex type with a lot of predefined functions. More on this in the standard library wiki(TODO).