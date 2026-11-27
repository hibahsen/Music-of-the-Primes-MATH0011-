# Music of the Primes

## Overview

A computational exploration of the relationship between prime numbers and the non-trivial zeroes of the Riemann zeta function, developed as part of the UCL Mathematical Methods II module.

The project uses numerical methods and visualisations to investigate Chebyshev functions and their connection to the distribution of prime numbers. It also extends these mathematical ideas into audio, translating the imaginary parts of the first 20 non-trivial zeta zeroes into a sequence of overlapping sound waves.

## Key Features

- **Prime number analysis:** Generates prime numbers up to 1000 and calculates their natural logarithms.
- **Chebyshev functions:** Implements the first and second Chebyshev functions, examining their relationship with prime number distribution.
- **Numerical verification:** Compares independently calculated values and checks agreement within numerical tolerances.
- **Zeta zero approximation:** Uses the first 20 non-trivial zeroes of the Riemann zeta function to construct a numerical approximation.
- **Visualisation:** Plots the Chebyshev functions and compares the zeta-zero approximation against the corresponding prime-counting-related expression.
- **Audio generation:** Converts the imaginary parts of the zeta zeroes into frequencies, progressively combining sine waves to produce a 20-second audio sequence.

## Technologies Used

- Python
- NumPy
- SymPy
- SciPy
- Matplotlib
- IPython

## How It Works

The programme first generates prime numbers up to 1000 and uses them to calculate the Chebyshev functions:

- The first Chebyshev function, θ(x), sums the logarithms of primes up to x.
- The second Chebyshev function, ψ(x), also accounts for prime powers.

These functions are evaluated numerically and visualised to investigate their behaviour and relationship with the distribution of prime numbers.

The project then uses the first 20 non-trivial zeroes of the Riemann zeta function to construct an approximation involving their imaginary parts. This is compared with an expression involving the second Chebyshev function.

Finally, the imaginary parts of the zeta zeroes are mapped to audio frequencies. Each successive one-second segment introduces another sine wave, creating a progressively layered sound sequence.

A collaborative project developed by Hiba, Svente and Alex as part of the UCL Mathematical Methods II module.

## Repository Contents

| File | Description |
|---|---|
| `music of the primes.txt` | Python source code containing the numerical calculations, visualisations and audio generation |
| `zeta_zero_imaginary_parts.txt` | Imaginary parts of the first 20 non-trivial zeroes of the Riemann zeta function |

## Running the Project

Install the required libraries:

```bash
pip install numpy sympy scipy matplotlib ipython
```

Run the Python source from the repository's root directory so that the zeta-zero data file can be located.

The source is currently stored as a `.txt` file. It can be opened in a Jupyter notebook or saved with a `.py` extension before execution.

The audio output is saved as `zeta_sound.wav`.

## Context

Developed as part of the UCL BSc Mathematics and Physics Mathematical Methods II module.
