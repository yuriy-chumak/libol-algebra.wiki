This functions accepts the same parameters as `matrix`:

(zeros . args)
--------------
Makes a zeroed copy of provided vector/matrix/tensor. Arguments the same as for `matrix` function (for now, will be updated to same as for `tensor` function when be done).
The original v/m/t remain unchanged.

```scheme
> (zeros 3 4)
#(#(0 0 0 0) #(0 0 0 0) #(0 0 0 0))

> (zeros [1 2 3] 4)
#(#(0 0 0) #(0 0 0) #(0 0 0) #(0 0 0))

> (zeros [1 2 3 4])
#(0 0 0 0)
```


(zeros! v)
----------
Initializes provided vector/matrix/tensor with zeros. The original v/m/t will change!

```scheme
> (define m [1 2 3]
            [4 5 6])
> (print m)
#(4 5 6)
> (zeros! m)
#(0 0 0)
> (print m)
#(0 0 0)
```


(ones . args)
-------------
Same as `zeros`, but with 1.


(ones! v)
---------
Same as `zeros!`, but with 1.


(fill v n)
----------
Makes a copy of vector/matrix/tensor filled with `n`. `n` should be a number (0, 1, 777, 3/7 or 2+4i, etc.) or a no-arguments function.
The original v/m/t remain unchanged.

```scheme
> (fill [1 2 3] 7)
#(7 7 7)

> (import (otus random!))
> (fill
   [[3 4] [5 7]]
   (lambda () (rand! 144)))
#(#(42 23) #(79 55))
```

(fill! v n)
-----------
Fills a vector/matrix/tensor with `n`. `n` should be a value (0, 1, 777, but not a 3/7 or 2+4i).
The original v/m/t will change!

```scheme
> (define m [[[1 2][3 4]]
             [[5 6][7 8]]
             [[9 5][3 3]]
             [[0 2][9 9]]])
> (print m)
#(#(#(1 2) #(3 4)) #(#(5 6) #(7 8)) #(#(9 5) #(3 3)) #(#(0 2) #(9 9)))

> (fill m 777)
#(#(#(777 777) #(777 777)) #(#(777 777) #(777 777)) #(#(777 777) #(777 777)) #(#(777 777) #(777 777)))
> (print m)
#(#(#(1 2) #(3 4)) #(#(5 6) #(7 8)) #(#(9 5) #(3 3)) #(#(0 2) #(9 9)))

> (fill! m 42)
#(#(#(42 42) #(42 42)) #(#(42 42) #(42 42)) #(#(42 42) #(42 42)) #(#(42 42) #(42 42)))
> (print m)
#(#(#(42 42) #(42 42)) #(#(42 42) #(42 42)) #(#(42 42) #(42 42)) #(#(42 42) #(42 42)))
```
