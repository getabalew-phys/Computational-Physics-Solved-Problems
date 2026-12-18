# Computational Physics

This repository brings together problems and projects from my Computational Physics courses at Addis Ababa University. Most of the work is written in Fortran, with some Python scripts and plots.

## Selected projects and results

- **Free fall with air resistance:** Solved the equation of motion using the Euler method and compared the numerical results with the analytical solution for two time steps, 0.1 s and 0.05 s. The velocity approaches a terminal value of about 52 m/s, unlike the continuously increasing velocity in the no-drag case. Reducing the time step also reduced the difference between the two numerical estimates.

- **Linear and nonlinear pendulum:** Compared Euler and fourth-order Runge-Kutta (RK4) solutions, including their energy stability. RK4 showed much better energy conservation than Euler. The nonlinear period increased with initial amplitude: from about 2.09 s at 0.1 rad to 2.23 s at 1.0 rad, a difference of 6.7% from the linear period.

- **One-dimensional Ising model:** Implemented a classical 1D spin chain with periodic boundary conditions using Metropolis sampling. For 150 spins, the simulated mean magnetization was -0.0077, close to the analytical value of zero. The simulated specific heat (0.4153) was also close to the analytical result (0.4200), while the mean energy showed a larger difference (-12.40 compared with -11.42).

- **Boltzmann distribution with the Metropolis algorithm:** Simulated the velocity distribution of a one-dimensional classical particle in thermal equilibrium at T = 4. The sampled velocity histogram followed the theoretical Maxwell-Boltzmann curve. The mean energy was 1.991, close to the expected value of 2.00, and the mean velocity was -0.0146, close to zero. A semilog plot also gave the expected slope of -1/β = -0.25. Repeating the simulation with a different initial velocity produced similar results.

## Other topics

The repository also includes exercises on root finding (bisection and Newton-Raphson), numerical integration, interpolation, ODE solvers, and Monte Carlo integration. The folders are arranged by assignments, quizzes, and individual projects. Some also contain the original problem sheets or short reports.

## Languages and tools

- Fortran 90/95
- Python (NumPy and Matplotlib)
- Gnuplot

## Running the programs

The programs are separate exercises. For a Fortran file, compile it with a Fortran compiler, for example:

```bash
gfortran program.f90 -o program
./program
```

Run a Python script with:

```bash
python script.py
```

Some programs save output to files for plotting. Check the relevant source file for input parameters and output details.

## License

MIT