# Numerical Methods in Calculus

Coursework in numerical analysis with Python from *Elementos de Cálculo Numérico* (Elements of Numerical
Calculus), Facultad de Ciencias Exactas y Naturales, Universidad de Buenos Aires (FCEN-UBA), first semester
of 2024.

The course covers floating-point arithmetic, ordinary and partial differential equations, direct and iterative
methods for linear systems, eigenvalues, nonlinear equations, interpolation, least squares, and numerical
integration. The repository contains three class notebooks, the practice exams and midterms, six problem
guides, and a collection of reference codes with one notebook for each topic. All notebooks are in Python and
are saved with their outputs.

The methods are written by hand. NumPy, SciPy and SymPy are used to check them, together with exact solutions,
observed orders of convergence and theoretical error bounds.

## Classes

| Class | Contents | Main result |
|---|---|---|
| [3. SIR epidemic model](Classes/class_3_epidemic_models_sir.ipynb) | Euler, modified Euler and Runge-Kutta 4 for a system; effect of measures that reduce transmission | In a population of 40 million with β = 0.37 and γ = 0.1 per day, infections peak on day 69 and 97% of the people are infected. On day 40, a reduction of β above 72.9% makes the epidemic recede |
| [4. Plotting and the Euler method](Classes/class_4_plotting_and_euler_method.ipynb) | Matplotlib, Malthus and logistic models, Lipschitz constants, truncation error, global error bound | The errors satisfy the theoretical bounds, which overestimate them by several orders of magnitude; sharper bounds are derived for both models |
| [5. Orders of convergence and systems](Classes/class_5_convergence_orders_and_ode_systems.ipynb) | Reduction of order, mass on a spring, four ships in pursuit, Sun-Earth-Moon problem | Measured orders 1, 2, 2 and 4 for Euler, Taylor 2, modified Euler and Runge-Kutta 4. Euler's method multiplies the energy of the spring by 1 + (ωh)² at every step |

## Exams

The exam notebooks are worked solutions.

| Exam | Contents |
|---|---|
| [Practice exam 1](Exams/practice_exam_1_sor_and_interpolation.ipynb) | Relaxation method (SOR) and spectral radius; interpolation at equispaced and Chebyshev nodes |
| [Practice exam 2](Exams/practice_exam_2_newton_least_squares_bvp.ipynb) | Newton's method with Jacobi iterations; least squares; boundary value problem |
| [Midterm 1](Exams/midterm_1.ipynb) | Newton's method in the plane, least squares fit, boundary value problem by finite differences |
| [Midterm 1, second solution](Exams/midterm_1_redo.ipynb) | The same exam solved again in vector form, with a fuller error analysis |
| [Midterm 2](Exams/midterm_2.ipynb) | Golden-section search; basins of attraction of Newton's method in the complex plane |

## Problem guides

| Guide | Contents |
|---|---|
| [3. Finite differences](Guides/guide_3_finite_differences.ipynb) | Boundary value problem; heat equation with the explicit scheme and its stability |
| [4. Linear systems](Guides/guide_4_linear_systems.ipynb) | Gaussian elimination with pivoting, operation count, PA = LU |
| [5. Iterative methods](Guides/guide_5_iterative_methods.ipynb) | Jacobi and Gauss-Seidel; exact convergence conditions for a two-parameter system |
| [6. Nonlinear equations](Guides/guide_6_nonlinear_equations.ipynb) | Bisection, secant, Newton-Raphson, systems, implicit Euler, basins of attraction of Newton's method |
| [7. Interpolation](Guides/guide_7_interpolation.ipynb) | Divided differences, Runge phenomenon, Chebyshev nodes, derivative conditions |
| [8. Least squares](Guides/guide_8_least_squares.ipynb) | Polynomial, exponential and general linear models; radioactive decay; error function |

The carbon-14 data file of Guide 8 is not available, so that exercise uses a synthetic sample, generated in the
notebook from the decay law with a half-life of 5730 years.

## General codes

| Topic | Contents |
|---|---|
| [1. Floating-point arithmetic](General-Codes/01_floating_point_arithmetic.ipynb) | Machine epsilon, cancellation, stability and conditioning |
| [2. Direct methods for linear systems](General-Codes/02_direct_methods_for_linear_systems.ipynb) | Gauss, LU, Cholesky, tridiagonal systems, Householder QR |
| [3. Iterative methods for linear systems](General-Codes/03_iterative_methods_for_linear_systems.ipynb) | Jacobi, Gauss-Seidel, SOR and the optimal relaxation parameter |
| [4. Eigenvalues](General-Codes/04_eigenvalues_power_methods.ipynb) | Power and inverse power methods |
| [5. Nonlinear equations](General-Codes/05_nonlinear_equations.ipynb) | Bisection, regula falsi, fixed point, secant, Newton, polynomial roots, systems |
| [6. Interpolation](General-Codes/06_interpolation.ipynb) | Undetermined coefficients, Lagrange, Newton, Chebyshev, Hermite |
| [7. Least squares](General-Codes/07_least_squares.ipynb) | Normal equations, QR, singular value decomposition, orthogonal polynomials |
| [8. Numerical integration](General-Codes/08_numerical_integration.ipynb) | Newton-Cotes, composite rules, Gauss-Legendre |
| [9. Ordinary differential equations](General-Codes/09_ordinary_differential_equations.ipynb) | One-step, adaptive and multistep methods, stability |
| [10. Heat equation](General-Codes/10_heat_equation_finite_differences.ipynb) | Explicit, implicit Euler and Crank-Nicolson schemes |

## Running the code

The notebooks were executed with Python 3.13 and the versions listed in `requirements.txt`. Each one is
self-contained and runs in under a minute.

```
pip install -r requirements.txt
jupyter notebook
```

## Reference

R. G. Durán, S. B. Lassalle, and J. D. Rossi, *Elementos de Cálculo Numérico* [Elements of Numerical Calculus],
course text, Departamento de Matemática, FCEN-UBA.

## Authorship

Author: Corte, Thiago. The exercise statements are course material, restated in English.
