An efficient parallel implementation of matrix multiplication program.

### Compiling and Running
* matrix-creator.c: util program to create 2 matrices of a given dimension to be used with multiplication program.
```
gcc matrix-creator -o creator
./creator <dimension>
```

* Parallel multiplier program
```
mpicc par-matrix-mult.c -o parmatrix
mpirun -np 10 ./parmatrix <dimension>
```