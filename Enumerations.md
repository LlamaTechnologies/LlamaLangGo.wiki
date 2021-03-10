Enumerations are syntactic sugar for scoped constants.  
The values starts at 0 and autoincrement.
```
enum Identifier { 
   VALUE_NAME,  // = 0
   VALUE_NAME2, // = 1
   VALUE_NAME3, // = 2
}
```
You can assign values to them
```
enum Identifier { 
   VALUE_NAME,  // = 0
   VALUE_NAME2 = 3,
   VALUE_NAME3, // = 4
}
```

Example of use
```
value : var = ENUM_NAME.VALUE_NAME;
value2 : ENUM_NAME = ENUM_NAME.VALUE_NAME2;
```