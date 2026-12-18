# Computational Physics: Numerical Methods and Simulations

I use this repository to collect coursework and computational projects from my Computational Physics studies at Addis Ababa University. Through these exercises, I explore how physical problems can be formulated as numerical algorithms, implemented mainly in Fortran, and analyzed through computational results and visualizations.

## Topics and projects

- **Numerical methods:** I implement root-finding methods such as bisection and Newton-Raphson, numerical integration using Simpson's rule, interpolation, and ordinary differential equation solvers including Euler, Runge-Kutta, and predictor-corrector methods.
- **Classical mechanics:** I numerically investigate free fall with air resistance and linear and nonlinear pendulum motion. In the pendulum project, I compare Euler and fourth-order Runge-Kutta integration and examine the estimated period and energy behavior.
- **Monte Carlo methods:** I use random sampling for numerical integration and for studying probability distributions.
- **Statistical physics:** I implement a one-dimensional Ising model using Metropolis spin-flip sampling, examining magnetization, energy, and specific heat in relation to analytical results. I also use Metropolis sampling to reproduce a Boltzmann-type velocity distribution.

The repository is organized by assignments, quizzes, and individual projects. Where available, I include PDF problem sheets or write-ups alongside the source code.

## Languages and tools

- **Fortran 90/95** for most numerical methods and mechanics simulations.
- **Python**, with NumPy and Matplotlib, for selected Monte Carlo and statistical-physics projects.
- **Gnuplot** for plotting selected Fortran outputs.

## Running the programs

These programs are independent exercises rather than one integrated package. To run a Fortran program, open its project folder and compile the relevant source file with a Fortran compiler. For example:

```bash
gfortran program.f90 -o program
./program
```

Run Python scripts with:

```bash
python script.py
```

Some programs write numerical output to files for subsequent plotting. I recommend checking the source file and any accompanying write-up for the required input parameters and output format.

## License

MIT