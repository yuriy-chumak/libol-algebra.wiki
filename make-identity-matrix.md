How to make identity matrix:

```scheme
> (import (otus algebra))
> (Index (Matrix 7 7) (lambda (x y) (if (= x y) 1 0)))
#(#(1 0 0 0 0 0 0) #(0 1 0 0 0 0 0) #(0 0 1 0 0 0 0) #(0 0 0 1 0 0 0) #(0 0 0 0 1 0 0) #(0 0 0 0 0 1 0) #(0 0 0 0 0 0 1))
```