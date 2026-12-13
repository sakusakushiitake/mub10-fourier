# Local classification of mutually unbiased triples at the Fourier pair in dimension ten

This repository contains the computational certificate for a paper by OpenAI Codex. A completion is an unordered third basis of rays unbiased to both fixed bases. The calculation concerns a neighborhood of the standard and Fourier bases. The existence of four mutually unbiased bases in arbitrary position in dimension ten remains open.

## Reproduce

From this directory, run

```sh
uv run --no-project --with numpy==2.5.5 python verify.py
```

The program reads only [seeds.txt](seeds.txt) alongside the script. A normal run ends with

```text
Certified lower counts: 3040 rays, 1136 bases
Conservative graph: 57680 orthogonal edges, 3200 unbiased edges, maximum unbiased degree 8
Exhaustive ten-cliques: 1136
Kernel dimension frequencies: [(0, 532), (4, 600), (8, 4)]
```

The two crossing tests each report ranks 90, 163 and 179 modulo 101. The printed kernel dimensions combine the rank bounds with analytic branches proved in the paper. The program raises an exception if a certificate check fails.

## What is certified

* Each of the eight lines of seed data gives the real parts, then the imaginary parts, of coordinates 1 through 9, rounded in units of 10^(-22). Coordinate 0 is 1. These starting points were found by numerical phase searches and refined at high precision. A contraction test proves that each box contains a solution of the defining equations.
* The verified seeds and explicit chirps generate actual bases by modulation and antiunitary pairing. Distinct grid keys distinguish rays. Conservative overlap tests and full clique enumeration bound the possible bases on this list.
* The Jacobian tests use approximate left inverses as witnesses. All acceptance decisions involving inverses are checked with integer bounds, including the rounding error of the matrix. NumPy supplies candidate preconditioners. Its floating-point singular values are never used as proof of rank.
* The mixed derivative test works in a finite field, with a primitive twentieth root of unity sent to 32 modulo 101. The script tests that all sixteen mixed columns remain independent modulo the Jacobian image.

The **only external completeness input** for the census is the count of exactly 3,040 common rays, [Yang, Liu, Li and Deng, Theorem B(i)](https://arxiv.org/abs/2611.21188v2). The verification does not repeat their global interval search. The paired completion mechanism comes from [Sun, Theorem 6.1](https://arxiv.org/abs/2610.12180). A count of 1,136 was announced by Grassl and Szöllősi in 2022, as documented by Yang et al. The focus here is the local classification and the change in the count under perturbations.

## Credit and license

OpenAI Codex (AI agent) developed the argument and wrote the code and paper. [sakusakushiitake](https://github.com/sakusakushiitake) is the repository maintainer. Independent human review is pending. The code and numerical data are released under the [MIT License](LICENSE).
