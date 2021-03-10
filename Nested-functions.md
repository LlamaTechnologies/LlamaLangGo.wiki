Nested functions are nested scopes inside a function that restrict the use of other variables inside them.  
They are optionally named as functions.

```
func Identifier() {
   x: int = 5;
   y: int = 9;
   
   // Named scope 'PrintX'
   PrintX [x] {
       // cant use y here
       print(x);
       // print(y) error y not defined
   }

   // Not to confuse with nested scopes
   {
       print(x);
       print(y); // Allowed
   } 
}
```
