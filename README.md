# A Ramsey lower bound for a five-cycle versus a clique

By **Print** and **Chtgpt**

This repository contains a Lean 4 proof that there are constants $C > 0$ and $t_0 \in \mathbb N$ such that for every integer $t \ge t_0$,

$$
r(C_5,K_t) \ge t^{3/2} \exp\!\left(-C(\log\log t)^3\right).
$$

All logarithms are natural. The Ramsey number is the least $n$ such that every simple undirected graph on $n$ vertices contains a five-cycle or an independent set of size $t$. The five vertices are distinct and chords are allowed.

## Reading the proof

[Focused.lean](Focused.lean) is self-contained apart from Mathlib. Search for the following declarations in the namespace `OddGirth.CycleLower`.

| Declaration | Role |
| --- | --- |
| `fiveRamsey` | States the graph property on a fixed set of $n$ vertices. |
| `rC5_isLeast` | Proves that `rC5 t` is the least order forcing this property. |
| `ramsey_C5_lower` | States and proves the bound with explicit quantifiers over $C$, $t_0$ and $t$. |

The proof constructs a graph with no short odd closed walk and shows that every sufficiently large vertex set contains an edge. Specializing the construction to $k=3$ excludes five-cycles. Choosing the order of the graph so that every $t$-set contains an edge then gives the lower bound.

## Checking the proof

The [toolchain](lean-toolchain) and [Lake configuration](lakefile.toml) specify Lean 4.37.1 and Mathlib v4.37.1. With Elan and Git installed, run these commands from the repository root.

```sh
lake update
lake exe cache get
lake build Focused
```

To inspect the axioms directly, run `lake env lean -DwarningAsError=true Focused.lean` and look for `OddGirth.CycleLower.ramsey_C5_lower` near the end of the output.

[The verification report](focused-check.txt) records a local check of 739 named theorems and a kernel replay of the declarations in this file. The main theorem uses only `propext`, `Classical.choice` and `Quot.sound`. The generator mentioned in the source header is unnecessary for checking this standalone file.

SHA-256 of the checked source file

```text
6d9d0ff54bc1cd7edc0526ddfb107f19a6d78fe7d956bed92b93799a0dff3593
```
