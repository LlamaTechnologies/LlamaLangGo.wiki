The main directive tells the compiler what function is the _entry-point_ of the program.  
The function should be of type `func(int32, []string) -> int32` or `func() -> int32`.  

```
#main
func entryPoint(argc: int32, argv: []string) -> int32 {
    return 0;
}
```