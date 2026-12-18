# Computational Physics

This repository brings together problems and projects from my Computational Physics courses at Addis Ababa University. Most of the work is written in Fortran, with some Python scripts and plots.

## Topics and projects

- **Numerical methods:** root finding (bisection and Newton-Raphson), numerical integration, interpolation, and ODE solvers such as Euler and Runge-Kutta methods.
- **Classical mechanics:** simulations of free fall with air resistance and linear and nonlinear pendulum motion, including comparisons of numerical methods.
- **Monte Carlo methods:** random sampling for numerical integration and probability distributions.
- **Statistical physics:** a one-dimensional Ising model using Metropolis spin-flip sampling, and a Metropolis simulation of the Boltzmann velocity distribution.

The folders are arranged by assignments, quizzes, and individual projects. Some also contain the original problem sheets or short reports.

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