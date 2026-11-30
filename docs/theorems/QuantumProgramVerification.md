# Quantum program verification: Shor and reusable foundations

Source review: 30 November 2026. This is a reference and integration roadmap,
not a new proof, an imported dependency, or a change to the atlas's checked
theorem graph.

## How fqchem proves Shor

The current Shor integration does **not** use quantum Hoare logic. It combines
ForShor's circuit semantics and finite-matrix model with fqchem's executable
classical decoding, probability laws and recursive factoring analysis.
The root [Lake configuration](../../lakefile.toml) pins ForShor to
[`a4628e560f4082df75491b9490b0585013bf99ac`](https://github.com/VerifiedQC/ForShor/tree/a4628e560f4082df75491b9490b0585013bf99ac).

The proof chain is:

1. [Fourier recovery and compilation](../../integrations/forshor/FQChemForShor/OrderFinding.lean):
   `fourierRecovery` derives the ideal single-shot lower bound
   `(4 / pi²) * phi(r) / r` from the measurement distribution and the good-outcome
   analysis. `executableDecoder` identifies the bounded natural-arithmetic
   continued-fraction decoder with the reference decoder. `programRecovery`
   proves a success bound for the allocated, lowered approximate circuit;
   `programGateCount` counts that same circuit.
2. [Bounded-error order finding](../../integrations/forshor/FQChemForShor/VerifiedOrderFinding.lean):
   `shorOrderFinding` combines ideal sampling, normalized compiled Born laws,
   independent repetitions and decoding. The compiled experiment has failure
   probability below `1/3`. Its total logical-gate bound is `O(L⁴)` and its
   decoder/aggregation data-path bit-operation bound is `O(L⁵)`.
3. [Recursive factoring](../../integrations/forshor/FQChemForShor/FactoringLaw.lean):
   `primeFactorization` proves that the output product is always the positive
   input and that all output factors are prime with probability at least `2/3`.
   [Factoring resources](../../integrations/forshor/FQChemForShor/FactoringResources.lean)
   supplies polynomial worst-case execution budgets for that adaptive routine.

ForShor's [matrix-model headline](https://github.com/VerifiedQC/ForShor/blob/a4628e560f4082df75491b9490b0585013bf99ac/ForShor/ShorVerification/Model/QuantumLib/Headline.lean)
interprets circuits as matrices, starts from basis vectors and expresses
measurement probabilities through squared norms of projected vectors. This
is a different presentation from proving a program with Hoare triples; it is
not less formal because it lacks that presentation. These are logical-circuit
results, not a noisy-device verification. Gate-array generation is explicitly
outside `factoringPolynomialResources`' execution counts.

## What DeepMind's library adds

Reviewed upstream revision:
[`489edc7039aa4cdded53724b39ea90e33d2c88b4`](https://github.com/google-deepmind/formal-quantum-computation/tree/489edc7039aa4cdded53724b39ea90e33d2c88b4).

The library formalizes classical–quantum programs, partial density operators,
observable-valued assertions, measurement, classical control and loops.
Its [`WP.lean`](https://github.com/google-deepmind/formal-quantum-computation/blob/489edc7039aa4cdded53724b39ea90e33d2c88b4/QuantumComputation/QuantumHoareLogic/WP.lean)
defines `Triple` and weakest preconditions, and proves `expect_wp` and
`wp_soundness`. The triple's meaning is an inequality between assertion
expectations before and after the program, not a deterministic assertion that
every measurement branch succeeds. Probability bounds can be expressed with
suitably scaled assertions.

The framework adapts Feng and Ying's
[Quantum Hoare Logic with Classical Variables](https://doi.org/10.1145/3456877).
The repository's companion reference is
[Discovering formally verified quantum programs with AI](https://arxiv.org/abs/2611.09822).
These are framework references, not proof dependencies of fqchem's present
Shor theorems.

### Candidate reuse map — bridge proofs still needed

| Existing fqchem area | Upstream component | Intended use, not an established fqchem result |
| --- | --- | --- |
| [Phase estimation](../../FQChem/Properties/PhaseEstimation.lean) | [QFT correctness](https://github.com/google-deepmind/formal-quantum-computation/blob/489edc7039aa4cdded53724b39ea90e33d2c88b4/QuantumComputation/Algorithms/QFT/QFT.lean) and [QFT weakest preconditions](https://github.com/google-deepmind/formal-quantum-computation/blob/489edc7039aa4cdded53724b39ea90e33d2c88b4/QuantumComputation/Algorithms/QFT/Verification.lean) | Connect fqchem's exact-grid Fourier identity to an implemented QFT/QPE program. QFT correctness alone is not a complete QPE theorem. |
| [Qubitized Hamiltonian simulation](../../integrations/qatlib/FQChemQatlib/Dynamics/LowChuangAllDimensions.lean) | [Clean ancilla contracts](https://github.com/google-deepmind/formal-quantum-computation/blob/489edc7039aa4cdded53724b39ea90e33d2c88b4/QuantumComputation/QuantumHoareLogic/CleanAncilla.lean) and [register embeddings](https://github.com/google-deepmind/formal-quantum-computation/tree/489edc7039aa4cdded53724b39ea90e33d2c88b4/QuantumComputation/Registers) | Specify PREPARE/SELECT and block-encoding subroutines, valid input encodings and workspace restoration, then connect the compiled program to the existing operator-error theorem. |
| [VQE](../../FQChem/StatePrep/VariationalOptimization/VQE.lean) and [VQE measurement](../../FQChem/Properties/ResponseAndEstimation/VQEMeasurement.lean) | [Classical–quantum syntax](https://github.com/google-deepmind/formal-quantum-computation/blob/489edc7039aa4cdded53724b39ea90e33d2c88b4/QuantumComputation/QuantumHoareLogic/Syntax.lean), measurement semantics and `WP` | Verify a concrete state-preparation/measurement routine. This does not prove that a classical optimizer converges or finds a global minimum. |
| Repeated state preparation and adaptive measurement | [Expected cost and termination](https://github.com/google-deepmind/formal-quantum-computation/blob/489edc7039aa4cdded53724b39ea90e33d2c88b4/QuantumComputation/QuantumHoareLogic/ResourceCounting/Loops.lean) | Prove restart-loop success, almost-sure termination and expected costs under explicit hypotheses. Keep expected costs distinct from worst-case budgets. |
| Logical resource estimates | [Circuit resource counting](https://github.com/google-deepmind/formal-quantum-computation/blob/489edc7039aa4cdded53724b39ea90e33d2c88b4/QuantumComputation/Circuits/ResourceCounting.lean) and [semantic cost models](https://github.com/google-deepmind/formal-quantum-computation/blob/489edc7039aa4cdded53724b39ea90e33d2c88b4/QuantumComputation/QuantumHoareLogic/ResourceCounting.lean) | Tie correctness and cost to the same program; specify whether a bound counts oracle calls, elementary gates, T gates, measurements or classical work. |

## Chemistry specifications worth comparing

The repository deliberately separates the core `QuantumComputation` library
from `QuantumComputationSpecs`. At the reviewed `main` revision the following
are **specifications with `sorry`-filled candidate definitions and theorem
bodies**, not completed proofs to import as established results:

- [THC block encoding](https://github.com/google-deepmind/formal-quantum-computation/blob/489edc7039aa4cdded53724b39ea90e33d2c88b4/QuantumComputationSpecs/Primitives/THCFactorization.lean):
  electron-sector agreement, a normalization and energy offset, synthesis
  error, clean scratch, a restored phase-gradient catalyst and T-count targets.
- [P450 low-energy estimation](https://github.com/google-deepmind/formal-quantum-computation/blob/489edc7039aa4cdded53724b39ea90e33d2c88b4/QuantumComputationSpecs/Algorithms/P450GroundEnergy.lean):
  a fixed rounded DFTHC Hamiltonian, an electron-number sector, an explicit
  energy decoder and RMS accuracy. Input eigenstate preparation and the
  Hamiltonian factorization error are not included in the energy-estimation
  accuracy/cost claim.
- [Photochemistry dynamics](https://github.com/google-deepmind/formal-quantum-computation/blob/489edc7039aa4cdded53724b39ea90e33d2c88b4/QuantumComputationSpecs/Algorithms/Photochemistry.lean):
  a discretized molecular Hamiltonian, time evolution up to global phase,
  spectral-norm accuracy and a spacetime-volume target. Initial-state
  preparation and a subsequent observable estimate are outside that target.

The upstream [README](https://github.com/google-deepmind/formal-quantum-computation/blob/489edc7039aa4cdded53724b39ea90e33d2c88b4/README.md)
points to a separate `discoveries` branch for AI-discovered implementations.
This review does not assess those implementations or their verification
artifacts. The distinction above describes the pinned `main` specifications,
not a claim that no solutions exist elsewhere.

## How to integrate without overstating coverage

1. Keep the chemistry mathematics and existing circuit proofs. Add a
   compositional program-contract layer where it reduces duplication.
2. Start with one small QFT/measurement or clean-workspace subroutine.
   Establish register/basis ordering, unitary action and measurement-law
   agreement between the fqchem/ForShor or Qatlib representation and `QProg`.
   A shared use of Lean and matrices is not itself a bridge theorem.
3. Prove the program contract and connect it to a chemistry statement with
   explicit state-preparation, sector and error assumptions. Keep model,
   discretization/factorization, simulation/synthesis and statistical errors
   separate before deriving an end-to-end bound.
4. Prove resource statements about that same program, with an explicit cost
   model. An abstract unitary/oracle call is not automatically a fault-tolerant
   gate-count or a classical bit-complexity bound.
5. Preserve fqchem's [axiom audit](README.md#axiom-audit). Do not allow a
   `QuantumComputationSpecs` proof hole into the checked dependency closure.
   Reaudit any selected implementation independently of its name or branch.

Toolchains need alignment first: fqchem's root uses Lean/Mathlib
`v4.36.0-rc2`; its Qatlib integration and the reviewed DeepMind library use
Lean `v4.35.0`. DeepMind pins both Mathlib and Physlib to `v4.35.0`.
The Qatlib integration is therefore a candidate starting environment, not
evidence that all package versions or mathematical representations already
interoperate.

For future Lean declarations, cite the original mathematical/algorithmic
paper in the docstring and name the reused framework plus its pinned module
when relevant. Label an external specification as a specification, not a
proved prerequisite. Atlas arrows must continue to come from actual Lean
constant dependencies; a related method or a bibliography link creates no
proof edge.
