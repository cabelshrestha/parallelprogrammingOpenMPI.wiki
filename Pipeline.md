A parallel program for pipeline communication.

### Compiling and Running
```
mpicc pipeline-optimized.c -o pipeline
mpirun -np 24 ./pipeline 15
```