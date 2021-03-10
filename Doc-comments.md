Llamalang has it's own documentation generator and own doc comments format. It can ouput in markdown format, html or json.  
Doc comments on types, source files and functions/methods are required to compile a release code.  
Some information is added by the compiler.  

## Source file doc-comment
```
/**
 * @SourceFile: Source file name.
 * @Content: Description about the content on this file.
 * @Author: Optional.
 **/
```

## Type/Annotation doc-comment
```
/**
 * @Type: Time.
 * @Represents: time in various formats.
 * @Field: name :: description.
 * @Field: name :: description.
 * @Colaborator: Optional.
 **/
```

## Function/Method doc-comment
```
/**
 * @Function: Add.
 * @Descr: Calculate the addition result of the parameters.
 * @Param: name :: description.
 * @Param: name :: description.
 * @Colaborator: Optional.
 **/
```

# Optional comments
## Namespaces doc-comment
```
/**
 * @Namespace: name.
 * @Content: description of what it contains or represents.
 * @Colaborator: Optional.
 **/
```

## Enum doc-comment
Tags are optionals.
```
/**
 * @Enum: name.
 * @Content: description of what it contains or represents.
 * @Tag: name :: description about a tag
 * @Colaborator: Optional.
 **/
```