Methods are like functions but in the namespace of the prototype that holds them.  
They have a hidden parameter `self` that is of the type _prototype_.  

```
// Method
func _prototype_ Identifier(param: int) -> _type {
    ...
}

// Function counterpart
func Identifier(self: _prototype_,  param: int) -> _type {
    ...
}
```

Example:
```
prot Figure {
   area: float64;
}

func Figure CalcArea() {
    // self is of type 'Figure'
    self.area = 5.0;
}
```

## constructors
If a method have the compiler directive `#constructor` they are a special kind of method and cant have the same signature as other method from the same prototype. They can have a return type but will be ignored at construction.

Given:
```
#costructor
func MyProt Constructor2(x: int) -> int {
    self.x = x;
    return x + 1;
}
```
Used as:
```
myProt : MyProt = MyProt(42); // calls to the method constructor with signature func(int);
```
Equivalent to:
```
myProt : MyProt;
_ = myProt.Constructor2(42);
```