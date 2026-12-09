# Keep client-side primitive and Executor code current

This guide collects **primitive-side changes that apply on top of the client-side primitives**:
removals and moves in the Sampler / Estimator result surface and in `Executor`'s `QuantumProgram`
inputs that you will still hit after your code is on the client-side (Executor-backed) `Sampler`
and `Estimator`. Some were deprecated before the client-side primitives shipped in 0.50.0, but they
only break, or are only worth acting on, on releases that come after it.

You will usually meet these alongside or after the primitive migration, but they do not depend on
it: each is an import-path change you can make on either implementation. The primitive migration
itself is covered by:

- [Migrate from the V1 primitives to client-side Sampler and Estimator](migrate-v1-to-client-side-primitives.md)
  — if your code still uses `quasi_dists`, `.values`, or the parallel-list `run()`.
- [Migrate from server-side to client-side Sampler and Estimator](https://quantum.cloud.ibm.com/docs/guides/migrate-to-client-side-primitives)
  — if you already use the V2 interface.
- [Migrate older SamplerV2 and EstimatorV2 option forms](migrate-older-v2-primitives.md)
  — if you pass a flat options dict or `optimization_level`.

Changes outside the primitives (account setup, sessions, backends, transpiler passes) are in
[Migrate IBM Quantum Compute Service APIs](migrate-non-primitive-apis.md).

## Do you need this guide?

You do if any of the following appear in your code:

- An import from `qiskit_ibm_runtime.utils.estimator_pub_result` or `qiskit_ibm_runtime.utils.json`.
- `CircuitItem`, `QuantumProgramItem`, `SamplexItem`, `DataTree`, `ChunkPart` / `ChunkSpan` /
  `ChunkTiming`, or `draw_chunk_timings` imported from `qiskit_ibm_runtime`.

## What this guide covers

| Area | What changed | Section |
| ---- | ------------ | ------- |
| Results | `utils.estimator_pub_result` and `utils.json` removed (0.52.0) | [Removed `utils` modules](#removed-utils-modules-estimator_pub_result-and-json) |
| Executor | `QuantumProgram` building blocks moved to samplomatic (deprecated 0.50.0) | [`QuantumProgram` building blocks](#quantumprogram-building-blocks-moved-to-samplomatic) |

---

## Removed `utils` modules: `estimator_pub_result` and `json`

Two more modules under `qiskit_ibm_runtime.utils` moved in **0.48.0** and were **removed in
0.52.0**, alongside `utils.noise_learner_result` (see
[Noise-learner results](migrate-non-primitive-apis.md#noise-learner-results-generators--rates--error)
in the non-primitive guide). On 0.52.0 and later,
importing the old paths raises `ModuleNotFoundError`.

| # | Incompatible change | Migration action |
| - | ------------------- | ---------------- |
| 1 | `from qiskit_ibm_runtime.utils.estimator_pub_result import EstimatorPubResult` | Import it from `qiskit_ibm_runtime.results`. |
| 2 | `from qiskit_ibm_runtime.utils.json import RuntimeEncoder, RuntimeDecoder` | Import them from `qiskit_ibm_runtime.json`, or from the top level: `from qiskit_ibm_runtime import RuntimeEncoder, RuntimeDecoder`. These two classes are the module's only public names. Anything else imported from `utils.json` was private and has no supported replacement. |

Both are import-path changes only; the classes behave the same.

References:

- [`qiskit_ibm_runtime.results`](https://quantum.cloud.ibm.com/docs/api/qiskit-ibm-runtime/results)
- [IBM Quantum Compute client release notes](https://quantum.cloud.ibm.com/docs/api/qiskit-ibm-runtime/release-notes)
  (0.48.0 move; 0.52.0 removal)

---

## `QuantumProgram` building blocks moved to samplomatic

In **0.50.0** several building blocks of `QuantumProgram` (the input to `Executor`) moved to the
`samplomatic` package. The old `qiskit_ibm_runtime` imports are **deprecated but still work** (on
0.52.1 they return the same objects), so this change is recommended, not required.

| # | Old import | New import |
| - | ---------- | ---------- |
| 1 | `from qiskit_ibm_runtime.quantum_program import CircuitItem, QuantumProgramItem, SamplexItem` | `from samplomatic.quantum_program import CircuitItem, QuantumProgramItem, SamplexItem` |
| 2 | `from qiskit_ibm_runtime.quantum_program.datatree import DataTree` | `from samplomatic.quantum_program.datatree import DataTree` |
| 3 | `from qiskit_ibm_runtime.results import ChunkPart, ChunkSpan, ChunkTiming` | `from samplomatic.quantum_program import ChunkPart, ChunkSpan, ChunkTiming` |
| 4 | `from qiskit_ibm_runtime.visualization import draw_chunk_timings` | `from samplomatic.visualization.draw_chunk_timings import draw_chunk_timings` |

**Keep importing `QuantumProgram`, `QuantumProgramResult`, and `QuantumProgramItemResult` from
`qiskit_ibm_runtime`.** Their base classes moved to samplomatic too, but `qiskit_ibm_runtime`
subclasses them, and those subclasses are what `Executor` works with. Do not swap them for the
samplomatic base classes.

The import paths above were checked against samplomatic 0.21.0, the version installed with
`qiskit-ibm-runtime` 0.52.1. There, `draw_chunk_timings` is only importable from the
`samplomatic.visualization.draw_chunk_timings` submodule, not from `samplomatic.visualization`
itself.

References:

- [IBM Quantum Compute client release notes](https://quantum.cloud.ibm.com/docs/api/qiskit-ibm-runtime/release-notes)
  (0.50.0)

---

## References

- [Migrate from server-side to client-side Sampler and Estimator](https://quantum.cloud.ibm.com/docs/guides/migrate-to-client-side-primitives)
- [Directed execution model](https://quantum.cloud.ibm.com/docs/guides/directed-execution-model)
- [IBM Quantum Compute client release notes](https://quantum.cloud.ibm.com/docs/api/qiskit-ibm-runtime/release-notes)
