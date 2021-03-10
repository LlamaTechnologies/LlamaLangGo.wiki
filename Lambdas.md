Lambdas also called anonymous functions are defined in this way.  
The parameters's types are inferred.
```
Figure.serializeFunc = (obj) -> {
    return Cast(obj, []byte);
});
```

If is single statement and has a return type the statement is returned.
```
Compare(array, (param1, param2) -> {
   param1.area == param2.area;
});
```