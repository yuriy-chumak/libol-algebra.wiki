Recursive Map
-------------

`(rmap f v1 ... vN)`

Vectors/matrices/tensors `v1` .. `vN` must have same shapes.

Function `f` must handle N arguments. The result of `f` combined into new v/m/t with same shape as source(s).

Examples
--------
```
> (import (otus algebra))
```

Negate vector/matrix/tensor:
```scheme
> (rmap - [1 2])
#(-1 -2)

> (rmap - [[ 1  2  3]
           [-1 -1 -1]
           [ 3  4 -9]])
#(#(-1 -2 -3) #(1 1 1) #(-3 -4 9))

> (rmap - [[ [1 -2] [-3 4]
             [3/7 0.2] [4+5i -3] ]
           [ [-2-17i (inexact -1.1)] [7 7]
             [+nan.0 (inexact 3.14)] [-inf.0 +inf.0] ]])
#(#(#(-1 2) #(3 -4) #(-3/7 -1/5) #(-4+5i 3)) #(#(2-17i 1.1) #(-7 -7) #(+nan.0 -3.14) #(+inf.0 -inf.0)))
;       #(#(
;           #(-1 2) #(3 -4)
;           #(-3/7 -1/5) #(-4+5i 3))
;         #(
;           #(2-17i 1.1) #(-7 -7)
;           #(+nan.0 -3.14) #(+inf.0 -inf.0) ))
```


```scheme
> (mmap max
   [[1 2] [3 4]]
   [[4 3] [2 1]]
   [[1 3] [5 7]]
   [[1 1] [1 1]] )
#(#(4 3) #(5 7))
```
