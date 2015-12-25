Plotting a time-dependent motion of a simple vibrating string by calculating its hyperbolic partial differential equation.

### Compiling and Running
```
mpicc wave-par.c -o parwave
mpirun -np <# of processes> ./parwave <l> <nb> <n> <steps> <dt>

e.g
mpirun -np 10 ./parwave 100 5 10000 0 0.00005
```


