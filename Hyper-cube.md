Parallel programs to create a hyper-cube of a given dimension and perform operations such as reduction on a Hamiltonian cycle, routing and broadcasting.

* hypercube-routing.c: program to create and perform routing on a hyper-cube in a parallel manner.
* hypercube-broadcast.c: broadcasting using spanning tree constructed on a hyper-cube along with routing in parallel.
* hypercube-hamiltonian-cycle.c: program that first creates a hypercube, maps a hamiltonian cycle and performs various types of reductions such as FORWARDREDUCE, BACKWARDREDUCE and FASTREDUCE. Both routing and broadcasting is also done in parallel.

### Compiling and Running
```
mpicc <prog> -o hyper
mpirun -np <processes> ./hyper <nodes> <messages>

e.g
mpicc hypercube-hamiltonion-cycle -o hyper
mpirun -np 9 ./hyper 3 5
```
