(mmap function v/m/t)
---------------------

```scheme
> (mmap
   (lambda (i) (if (> i 3) 1 0))
   [[3 4] [5 2]] )
#(#(0 1) #(1 0))
```
