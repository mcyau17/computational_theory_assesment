# SHA-256 Implementation and Analysis - Winter 25/26 Assessment

## Overview

This repository contains a Python implementation and analysis of the SHA-256 cryptographic hash algorithm, following the FIPS 180-4 Secure Hash Standard. The work demonstrates key concepts including binary operations, SHA-256 constants, message padding, block parsing, hash computation, and password security analysis.

The repository is structured as a reproducible Jupyter notebook environment, making it easy for an informed computing professional to understand and execute.

---

## Repository Structure

.
├── problems.ipynb # Main notebook containing all problem solutions
├── README.md # This file
├── .gitignore # Standard Python and Jupyter ignores
└── requirements.txt # Required packages (numpy)


- **problems.ipynb**: Contains all five problems with explanations, code, and tests.  
- **requirements.txt**: Lists external Python packages required:
  ```text
  numpy

## Setup Instructions

### Clone the repository:

git clone <repository_url>
cd <repository_name>


### Create a virtual environment (optional but recommended):

python -m venv .venv
source .venv/bin/activate  # Linux/macOS
.venv\Scripts\activate     # Windows


### Install dependencies:

pip install -r requirements.txt


### Launch Jupyter Notebook:

jupyter notebook


### Open problems.ipynb and run cells top to bottom, or use Run All Cells to execute all solutions and tests.

## Problem Breakdown
### Problem 1: Binary Words and Operations

Implemented SHA-256 bitwise functions: Parity, Ch, Maj, Sigma0, Sigma1, sigma0, sigma1.

All functions are tested with examples using 32-bit unsigned integers (numpy.uint32).

### Problem 2: Fractional Parts of Cube Roots

Generated the first 64 prime numbers and computed the first 32 bits of the fractional parts of their cube roots.

Results are presented in hexadecimal and verified against the SHA-256 standard constants.

### Problem 3: Padding

Implemented block_parse(msg) generator to process messages according to FIPS 180-4 Sections 5.1.1 and 5.2.1.

Supports messages of arbitrary length and ensures correct padding and block sizes.

### Problem 4: Hash Computation

Implemented the SHA-256 compression function in hash(current, block).

Processes a 512-bit block to produce the next hash value using the message schedule, round constants, and bitwise functions.

Verified correctness with sample inputs.

### Problem 5: Password Hash Analysis

Recovered three SHA-256 hashed passwords using dictionary-based brute-force analysis.

Explained why the attack succeeded and suggested improvements using salting, slow hash algorithms (bcrypt, scrypt, Argon2), and strong password policies.

## Notes on Reproducibility

All computations use NumPy to ensure correct 32-bit arithmetic and reproducibility.

Cells are structured to run independently top to bottom.

Testing cells include print statements and assertions to verify correctness.

Before submission, the notebook has been verified with Kernel → Restart & Run All to ensure no errors occur.

## References

    FIPS PUB 180-4: Secure Hash Standard (SHS), NIST, 2015
    https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf

    NumPy Documentation: https://numpy.org/doc/

    Password security guidelines: OWASP https://owasp.org/

