# Computational Physics: Numerical Methods and Simulations

This repository collects coursework and computational projects developed during the Computational Physics courses at Addis Ababa University. The work focuses on translating physical problems into numerical algorithms, implementing them mainly in Fortran, and examining the results through plots and computational analysis.

## Topics and projects

- **Numerical methods:** root finding (bisection and Newton-Raphson), numerical integration (Simpson's rule), interpolation, and ordinary differential equations using Euler, Runge-Kutta, and predictor-corrector methods.
- **Classical mechanics:** numerical simulations of free fall with air resistance and linear and nonlinear pendulum motion. The pendulum work compares Euler and fourth-order Runge-Kutta integration and examines the estimated period and energy behavior.
- **Monte Carlo methods:** random sampling for numerical integration and simulations involving probability distributions.
- **Statistical physics:** a one-dimensional Ising model using Metropolis spin-flip sampling, with magnetization, energy, and specific heat examined against analytical results; and a Metropolis sampler used to reproduce a Boltzmann-type velocity distribution.

The repository is organized by assignments, quizzes, and individual projects. Many project folders also contain PDF problem sheets or write-ups alongside the source code.

## Languages and tools

- **Fortran 90/95** for most numerical methods and mechanics simulations.
- **Python** with NumPy and Matplotlib for selected Monte Carlo and statistical-physics projects.
- **Gnuplot** for plotting selected Fortran outputs.

## Running the programs

The programs are independent exercises rather than one integrated package. Open the relevant project folder and compile a Fortran source file with a Fortran compiler, for example:

```bash
gfortran program.f90 -o program
./program
```

Run Python scripts with:

```bash
python script.py
```

Some programs write numerical output to files for subsequent plotting. Check the source file and any accompanying write-up for the required input parameters and output format.

## License

MIT