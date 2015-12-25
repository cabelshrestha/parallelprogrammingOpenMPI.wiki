A parallel program to calculate partial sum and distribute the total sum of a list of length n using 1 master and n slave processes.

### Compiling and Running
```
mpicc partial-sum.c -o partialsum
mpirun -np 8 ./partialsum 7
```