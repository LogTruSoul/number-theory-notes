# Number theory notes

**Hanxiao Zhang** · [zhanghanxiao@westlake.edu.cn](mailto:zhanghanxiao@westlake.edu.cn)

Four research drafts dated 12 December 2026. Each paper includes its assumptions, proofs and references. Comments and corrections are welcome.

| Paper | Files |
| --- | --- |
| Sums of two powerful numbers under truncated Vojta on products of lines | [PDF](Erdos943.pdf) · [LaTeX](Erdos943.tex) |
| How often can a number be written as a sum of two coprime cubes? | [PDF](CoprimeCubes.pdf) · [LaTeX](CoprimeCubes.tex) |
| When do divisor counts determine the prime exponents of neighbours? | [PDF](DivisorTests.pdf) · [LaTeX](DivisorTests.tex) |
| Geometric progressions of powers of two in the Linnik–Goldbach problem | [PDF](LinnikFour.pdf) · [LaTeX](LinnikFour.tex) |

## Scope

The first two papers assume the rational-point case of the truncated Vojta inequality on products of projective lines. Each states the precise inequality as (V).

- **Powerful numbers.** Under (V), the first paper derives the subpower bound in [Erdős Problem 943](https://www.erdosproblems.com/943) and a short-interval estimate related to [Problem 942](https://www.erdosproblems.com/942). The logarithmic order in Problem 942 remains undetermined.
- **Coprime cubes.** Under (V), the second paper bounds the number of primitive representations uniformly and studies how the count depends on the primes allowed in denominators. The general bound in [Problem 829](https://www.erdosproblems.com/829) remains open in this argument.
- **Divisor counts.** The third paper bounds false matches even when the test order can be chosen after seeing the two integers. It uses the [quantitative binary Elliott estimate and local limit theorem of Visio-Vanitas](https://github.com/Visio-Vanitas/all-scales-eps-elliott/blob/c0eb4c84dda75f7c2baaa7927cfa5b72f695a960/lean/AllScalesEPSElliott/UnconditionalMain.lean).
- **Linnik–Goldbach.** Starting from [Droll’s weighted four-power estimate under Dirichlet GRH](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/762c8e6972025590d824ad965b8da34794e4b2e1/lean/Conjectures/Goldbach/LinnikFourUnconditional.lean#L19-L23), the fourth paper finds four disjoint geometric progressions with a common ratio. Every choice of one term from each leaves an even number with many Goldbach representations. The proof retains all four powers of two.

Each LaTeX source is self-contained. The PDFs were compiled with Tectonic.
