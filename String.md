A string type represents the set of string values. A string value is a (possibly empty) sequence of characters.  
The number of characters is called the length of the string and is never negative.  
The underlying type of a string is an array. Every function valid for arrays is valid for strings.  
The predeclared string type is: `string`

The length of a string can be discovered using the built-in function `len`.
```
s : string = "Hello world";
length : uint64 = len(s);
```

## Note
String is a complex type with a lot of predefined functions. More on this in the standard library wiki(TODO).