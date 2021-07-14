Vectors
-------

Vector is a one-dimensional array.

A Vector can be declared:

* using native lisp syntax, and it's values can be any applicable number or boolean value
```scheme
> [1 2 3 4 5]
#(1 2 3 4 5)

> [0 -3 3/7 16+4i 7.12 (inexact 7.12) 123456789876543213546576666777757575757444 +inf.0]
#(0 -3 3/7 16+4i 178/25 7.12 123456789876543213546576666777757575757444 +inf.0)
```

* as a copy of existing vector
```scheme
> (define v [1 2 3 4 5])
> (print v)
#(1 2 3 4 5)
> (Copy v)
#(1 2 3 4 5)
```

* as an uninializied vector of N elements (it's not guaranteed that the vector will be initialized with zeros, it can be a #false constants for example)
```scheme
> (Vector 14)
#(0 0 0 0 0 0 0 0 0 0 0 0 0 0)
```

* as a vector of zeros
```scheme
> (Zeros 14)
#(0 0 0 0 0 0 0 0 0 0 0 0 0 0)
```

* as a vector of `1`s
```scheme
> (Ones 42)
#(1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1)
```

* as a vector of any applicable repeating value
```scheme
> (Fill (Vector 17) -33)
#(-33 -33 -33 -33 -33 -33 -33 -33 -33 -33 -33 -33 -33 -33 -33 -33 -33)
```

Matrices
--------

Matrix is a two-dimensional array.

A Matrix can be declared:

* using native lisp syntax, and it's values can be any applicable number or boolean value
```scheme
> [[1 2 3]
   [4 5 6]
   [7 8 9]]
#(#(1 2 3) #(4 5 6) #(7 8 9))
```

* as a copy of existing matrix:
```scheme
> (define v [[1 2 3][4 5 6][7 8 9]])
> (print v)
#(#(1 2 3) #(4 5 6) #(7 8 9))
> (copy v)
#(#(1 2 3) #(4 5 6) #(7 8 9))
```

* As a matrix of N same vectors.
```scheme
> (matrix [1 2 3] 4)
#(#(1 2 3) #(1 2 3) #(1 2 3) #(1 2 3))
```

* As an uninializied matrix of rows*columns elements.
```scheme
> (matrix 3 4)
#(#(0 0 0 0) #(0 0 0 0) #(0 0 0 0))
```

* As a matrix of `0`s:
```scheme
> (zeros 3 7)
#(#(0 0 0 0 0 0 0) #(0 0 0 0 0 0 0) #(0 0 0 0 0 0 0))
```

* As a matrix of `1`s:
```scheme
> (ones 1 3)
#(#(1 1 1))
```

* As a matrix of an any applicable same value:
```scheme
> (fill (matrix 2 3) -1)
#(#(-1 -1 -1) #(-1 -1 -1))
```

* As a matrix with zeros (ones) with same shape of other matrix:
```scheme
> (define m (matrix 2 5))
> (print m)
#(#(0 0 0 0 0) #(0 0 0 0 0))
> (ones m)
#(#(1 1 1 1 1) #(1 1 1 1 1))
```
