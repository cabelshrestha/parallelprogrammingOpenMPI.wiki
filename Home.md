# Parallel Programming with Open MPI
Parallel Programming in C using Open MPI (Message Passing Interface).

## Reference
http://www.open-mpi.org/

## Package Details

### Mandelbrot
Program to calculate mandelbrot set and plot its fractal to a .ppm image file. This package contains both sequential and parallel implementations. Three types of parallel implementations are done to compare speed-upp.

* Blocking: using blocking API MPI_Send and MPI_Recv.
* Non-blocking: using non-blocking API MPI_Iprobe.
* Workerfarm: Extending non-blocking implementation to use worker-farm method. Essentailly, data calculation (task) is dividen into small chunks. Each worker(slave process), after done with its first assigned chunk, gets more chunks to work on until calculation is complete. This method makes use of the speed of the faster workers to get the calculation done sooner.

#### Compiling and Running
* Sequential
```
gcc MandelBrot-sequential.c -o seq
./seq <width> <height> <real-min> <real-max> <image-min> <image-max> <map-file> <output-file>

e.g
./seq 1024 768 -0.7801785714285 -0.7676785714285 -0.1279296875 -0.1181640625 maps/grey.map frac.ppm
```

* Parallel
```
mpicc ParallelMandelbrot-blocking.c -o blocking
mpirun -np <# of processes> ./blocking <width> <height> <real-min> <real-max> <image-min> 
<image-max> <map-file> <output-file>

e.g
mpirun -np 10 ./blocking 1024 768 -0.7801785714285 -0.7676785714285 -0.1279296875 -0.1181640625 
maps/grey.map frac.ppm
```

### Vibrating String
Plotting a time-dependent motion of a simple vibrating string by calculating its hyperbolic partial differential equation.




