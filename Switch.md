Switch statement execute a case given certain input.
It has better performance than an multiple if statements when is dealing with integers but LlamaLang also provides support for strings, booleans and floating types (they are syntactic sugar for if/elif/else statements).

Boolean
```
switch(0 > 10) {
case TRUE:
    Print("true");
case FALSE:
    Print("false");
}
```
Integer
```
x: int = 10;
switch(x) {
case 0:
    Print("x is 0");
case 1:
    Print("x is 1");
default:
    Print("x is not equals to 0 or 1");
}
```
float
```
x: float64 = 1.0;
switch(x) {
case 0.0:
    Print("x is 0.0");
case 1.0:
    Print("x is 1.0");
default:
    Print("x is not equals to 0.0 or 1.0");
}
```
string
```
x: string = "Hello";
switch(x) {
case "Bye":
    Print("exit...");
case "Hello":
    Print("Welcome!");
default:
    Print("invalid command");
}
```

## Fallthrough
Cases in switchstatements dont allow for fallthrough unless specified by the _compiler directive_ `#fallthrough`.  
  
Example:
string
```
x: string = "Hello";
switch(x) {
case "Greetings":
    Print("Oh you are very formal.");
    #Fallthrough // it will fall through hello case so it will prints "welcome" too.
case "Hello":
    Print("Welcome!");
default:
    Print("exit...");
}
```
