---
name: tl-autodl-candidate-evaluator
description: Use when changing or reviewing this repository’s workflow caller or documentation for its syntax-only Transfer-Learning AutoDL candidate-evaluator check.
---

# tl-autodl-candidate-evaluator

Use this skill when working on this repository’s consumer workflow or explaining its documented validation. The README says this repository calls only the reusable `tl-autodl-candidate-evaluator` validator. Its upstream source is `Transfer-Learning/python/autodl/candidate_evaluator.py` at commit `400dfc0533c7026a6927762a875cdf8aa2b67516`.

## Workflow

1. Read the README and inspect only the relevant caller workflow before proposing changes. Preserve the consumer’s limited purpose; do not infer validator APIs or behavior from its name.
2. Keep validation syntax-only. The documented check is `python -m py_compile`: it checks syntax/bytecode and does not import the module, execute its function, or establish correctness. Review edits to the caller for consistency with that boundary.
3. The README says the caller is restricted to `workflow_dispatch` pending publication of the upstream reusable workflow at `.github/workflows/transfer-learning-validation-suite.yml`. It also describes `@main` as provisional and says to replace it with the immutable SHA of the commit containing the suite before the first dispatch. Do not dispatch a workflow or silently change that reference; raise the prerequisite and obtain explicit authorization for any dispatch.
4. For local checks, use syntax/static inspection only (for example, inspect or parse changed YAML where a suitable parser is already available). Do not import or run the candidate-evaluator module, claim runtime or behavioral validation, or start unrelated jobs.

## Boundaries and reporting

- Do not perform a deep audit of the upstream project or invent undocumented APIs, implementation details, test results, or workflow availability.
- Do not run training, benchmarks, GPU workloads, or other expensive or hardware-affecting checks; this consumer documents no such purpose.
- Report exactly what files or configuration were inspected and what static/syntax check, if any, was performed. Distinguish a syntax check from runtime, behavioral, or hardware validation, and state any unverified upstream workflow/ref prerequisite or other limitation.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
