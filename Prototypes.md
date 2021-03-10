A prototype is a sequence of named elements, called fields, each of which has a name and a type.  
Within a struct, field names must be unique. They are not initialized (garbage value) unless specified.
Field names that begins with `_` (underscore) are private.  
There can be many _blank identifiers_ and are inaccessible.  

```
// An empty anonymous prototype.
prot {}

// A prototype named 'Figure' with 4 fields
// 2 of them private.
prot Figure {
	x : int = 42; // Initializes to 42
	u : float32;
	_ : float32;  // padding
	_A : []int
	_F : func()
}
```
use
```
figure1 : Figure;
print(figure1.x)
```

## Compiler note
The fields are stored in memory in the same order they are defined and do not add padding automatically that is up to the programmer.