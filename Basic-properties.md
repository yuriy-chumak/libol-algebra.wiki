Basics
======
[next >](Creation)

Shape - The dimensions of the array
-----------------------------------

Returns a *list* of integers indicating the size of the array in each dimension. For a matrix with n rows and m columns, shape will be (n m).

```scheme
> (print (Shape [[1 2 3] [4 5 6]]))
(2 3)
```

The number of dimensions can be retrieved using lisp built-in function *length*.
```scheme
> (print (length (Shape [[1 2 3] [4 5 6]])))
2
```

---
[Creation](Creation)
--------------------
