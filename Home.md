Basic definitions
=================
```
(import (otus algebra))
```

Warning: Otus Lisp is a functional language, so the use of impure functions (that contains "!" sign in the name) is only allowed in cases you really need to. Additionally, the use of impure functions is very limited.

Arrays
------

An array is the homogeneous multidimensional table of elements. Each array element that is not a subarray can be either a number (*real*, *integer*, *rational*, *complex*, or *inexact*) or a boolean constant (*#true* or *#false*).

The one-dimensional array is named `Vector` (not to be confused with the native lisp type `vector`). The two-dimensional is named `Matrix`. Three- and more-dimensional - `Tensor`.

Arrays containing only *inexact* numbers are a special case and (will) have a very fast native math implementation.

TOC
===

* [Creation](Creation).

Vectors
-------

Vector is a one-dimensional array. Vector can be declared using several ways:

* by it's values which can be any applicable number:
```scheme
> [1 2 3 4 5]
#(1 2 3 4 5)

> [0 -3 3/7 16+4i 7.12 (inexact 7.12) 123456789876543213546576666777757575757444]
#(0 -3 3/7 16+4i 178/25 7.12 123456789876543213546576666777757575757444)
```

* As a copy of existing vector:
```scheme
> (define v [1 2 3 4 5])
> (print v)
#(1 2 3 4 5)
> (copy v)
#(1 2 3 4 5)
```

* As an uninializied vector of N elements.
```scheme
> (vector 14)
#(0 0 0 0 0 0 0 0 0 0 0 0 0 0)
```

* As a vector of `0`s:
```scheme
> (zeros 14)
#(0 0 0 0 0 0 0 0 0 0 0 0 0 0)
```

* As a vector of `1`s:
```scheme
> (ones 42)
#(1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1)
```

* As a vector of an any applicable same value:
```scheme
> (fill (vector 17) -33)
#(-33 -33 -33 -33 -33 -33 -33 -33 -33 -33 -33 -33 -33 -33 -33 -33 -33)
```

Matrices
--------

A matrix is a rectangular array of numbers or a vector of a vectors in other words.

Matrix can be declared using several ways:
* by it's values which can be any applicable number:
```scheme
> [[1 2 3]
   [4 5 6]
   [7 8 9]]
#(#(1 2 3) #(4 5 6) #(7 8 9))
```

* As a copy of existing matrix:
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
