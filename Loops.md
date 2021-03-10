For loop flows LlamaLang provides the for statement.
`for (start, condition_to_exec, post) {...} `  

Traditional for example
```
for (i : int = 0; i < 10; i++) {
   ...
}
```

While loop
```
for (; i < 10;) {
   ...
}
```

Do while loop
```
for (;;) {
   ...
   if (i > 10)
      break;
}
```

## For each
```
xs : [5]int = {5, 6, 7, 8 ,3};
foreach (x: var ; xs) {
   println(x);
}
```
## Break and Continue
### Break
Sometimes is useful to break a loop from within that's made with the `break` keyword.  
A good example is the above _do while loop_.  
But sometime it useful to break an outer loop from a nested inner loop.
For that LlamaLang label the loops with indeces. The inner loop is always index 0 and increases outwards.  
  
Example 0
```
for (i : int = 0; i < 10; i++) {
    for (j : int = 10; j > 0; j--) {
       if (j==i) {
          break 1;   // breaks the i for loop
       }
    }
}
```

Example 1
```
for (i : int = 0; i < 10; i++) {
    for (j : int = 10; j > 0; j--) {
       if (j==i) {
          break 0;   // breaks the j for loop | same as 'break'
       }
    }
}
```

Example 2
```
for (i : int = 0; i < 10; i++) {
    for (j : int = 10; j > 0; j--) {
       if (j==i) {
          break 0;   // breaks the j for loop | same as 'break'
       }
    }
    for (j : int = 10; j > 0; j--) {
       if (j==i) {
          break 1;   // breaks the i for loop
       }
    }
}
```

Example 3
```
for (i : int = 0; i < 10; i++) {
    for (j : int = 10; j > 0; j--) {
        for (k : int = 10; k > 0; k--) {
           if (j==i) {
               break 2;   // breaks the i for loop
           }
        }
    }
}
```

### Continue
Sometimes is useful to pass to the next iteration as early as possible or given a condition.  
```
for (i : int = 0; i < 10; i++) {
   if (i == 2)
      continue;  // Omits 3rd iteration
   ...
}
```