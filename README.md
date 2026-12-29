# Mutation Testing to Strengthen Test Oracles

This repository contains a Colab-ready pilot experiment for studying whether LLM-generated Java tests become better at detecting faults when test generation is guided by explicit program logic or mutation feedback.

The experiment uses five QuixBugs-style Java tasks. Each task provides the model with a focal implementation containing a realistic bug, while the corresponding fixed implementation and final evaluation mutants remain hidden until evaluation. The notebook runs the Gemma 4 12B Instruct model (`google/gemma-4-12B-it`) locally with 4-bit quantization.

## Experimental arms

- **A — Baseline:** Generate JUnit 5 tests directly from the focal method. Repair compilation errors only.
- **B1 — Logic-guided tests:** Independently infer the method's intent and reachable decision paths, then generate tests from a decision table. Repair compilation errors only.
- **B2 — Mutation-guided refinement:** Start from Arm A's suite when it compiles against both implementations, then refine it once using task-specific high-signal mutant feedback.

The held-out fixed implementations and PIT mutators are not provided to any arm during generation or repair. The notebook evaluates tests against the fixed and buggy implementations and reports Ground-Truth Assertion Pass Rate (APR), Fault Detection Rate (FDR), and—when a suite passes on the fixed implementation—a held-out PIT mutation score. This separation is intended to keep generation feedback distinct from the final evaluation oracle.

## Run the experiment

1. Open [oracle_strength_pilot.ipynb](./oracle_strength_pilot.ipynb) in Google Colab and select a GPU runtime.
2. Run the notebook from the top. Its setup cell installs Maven and the pinned Transformers, Hugging Face Hub, Datasets, PyArrow, Accelerate, and bitsandbytes versions. Colab provides PyTorch and the scientific Python stack.
3. If prompted, accept the Gemma model terms and authenticate with Hugging Face in Colab. Do not put an access token in the notebook.
4. Review the experiment controls near the top of the notebook. The default is one trial; increase `N_TRIALS` for additional observations. `DRY_RUN = True` exercises the pipeline with deterministic mock responses without loading Gemma; use it for pipeline validation, not for collecting model results.

Java/PIT evaluation requires the notebook's Java and Maven setup. A GPU runtime and sufficient memory are required for Gemma 4 12B; availability depends on the Colab session. The notebook saves run outputs, including prompts and per-task logic artifacts, under `pilot_runs/`.

## Interpretation

This is a small, exploratory pilot—not a large-scale benchmark. In particular, the default single trial is for pipeline execution and is not enough to support strong statistical conclusions. Tests that fail on the fixed implementation do not receive a held-out mutation score; simulator mode (`RUN_JAVA_EXECUTION = False`) is for pipeline testing and does not calculate mutation scores.
