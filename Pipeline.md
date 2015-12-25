A parallel program for pipeline communication.

### Compiling and Running
```
mpicc -O3 pipeline-optimized.c -o pipeline
mpirun -np 24 -machinefile hosts pipeline 15
```