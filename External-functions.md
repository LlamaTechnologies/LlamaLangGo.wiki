As many libraries are in C/C++ language it is useful to give the programmer a way use those functions from LlamaLang.  
The way is through a predefined annotation `@Extern(language = "")`.

C Example
```
@Extern("C")
func exit(code: int32) -> void;

@Extern("C")
prot HANLDE;
```