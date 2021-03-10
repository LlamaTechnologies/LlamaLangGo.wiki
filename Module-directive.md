The module directive `#module "ModuleName"` declares that the current source file is part of the ModuleName module. It is permitted only once per file and it should be the first statement after the optional _source-file-comment_.

Example:
```
/**
 * @SourceFile: MyApp.llang
 * @Description: My first program
 */
#module "MyApp"

#include ...

#main
...
```