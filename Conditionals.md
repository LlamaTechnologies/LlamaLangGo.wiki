For conditional flow LlamaLang provides the if/elif/else statement  
`if (boolean expression) {...}`  


Simple if
```
if (4 > 3) {
   Print("4 is grater than 3");
}
```

if/else
```
if (4 < 3) {
   // does not execute this code
   Print("4 is less than 3");
} else {
   Print("4 is grater than 3");
}
```
if/elif/else
```
if (4 < 3) {
   // does not execute this code
   Print("4 is less than 3");
} elif (4 > 3) {
   Print("4 is grater than 3");
}else {
   // does not execute this code
   Print("4 is equal to 3");
}
```