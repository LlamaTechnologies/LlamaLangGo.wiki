You can override operators in LlamaLang for custom types and prototypes.  
For types is the same way as prototypes.  

`func _prototype-type_ OperatorName(args)`  

## Assign operator
The assign operator is useful to decide if an array field is going to be copied or just referenced.  
```
func $T Operator=() -> string
```

## Print Operator
Called by the print function to represent the type.
```
func $T OperatorPrint() -> string
```

## Other operators
| name   |            method signature                |
|--------|--------------------------------------------|
|  []    | func $T Operator[](other : uint64) -> *$T  |
|  +     | func $T Operator+(other : $T)  -> $T       |
|  -     | func $T Operator-(other : $T)  -> $T       |
|  *     | func $T Operator*(other : $T)  -> $T       |
|  /     | func $T Operator/(other : $T)  -> $T       |
|  %     | func $T Operator%(other : $T)  -> $T       |
|  +=    | func $T Operator+=(other : $T) -> *$T      |
|  -=    | func $T Operator-=(other : $T) -> *$T      |
|  *=    | func $T Operator*=(other : $T) -> *$T      |
|  /=    | func $T Operator/=(other : $T) -> *$T      |
|  %=    | func $T Operator%=(other : $T) -> *$T      |
|  >     | func $T Operator>(other : $T)  -> bool     |
|  >=    | func $T Operator>=(other : $T) -> bool     |
|  <     | func $T Operator<(other : $T)  -> bool     |
|  <=    | func $T Operator<=(other : $T) -> bool     |
|  ==    | func $T Operator==(other : $T) -> bool     |
| BitOr  | func $T OperatorBitOr(other : $T) -> $T    |
|  & AND | func $T Operator&(other : $T)  -> $T       |
|  ^ XOR | func $T Operator^(other : $T)  -> $T       |
