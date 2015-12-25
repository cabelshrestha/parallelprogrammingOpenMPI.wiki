A parallel program to solve upper triangular system of equations using Type 2 Pipeline algorithm.

### Compiling and Running
```
mpicc par-triangular-equations.c -o pareq
mpirun -np 10 ./pareq
```