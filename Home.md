# APORIA Wiki

APORIA is a local instrument for studying where a numerical computation becomes difficult to trust. You describe a model and its parameter domain, state any rules you know, and APORIA samples the domain, gathers evidence, and builds a three-label [Trust Atlas](https://github.com/bhogesararam23/aporia-engine/wiki/Trust-Atlas) with findings tied to the executions that produced them.

The current implementation includes an Aporia DSL compiler, a scalar interpreter, a batch evaluator, an adaptive campaign driver, evidence calibration and fusion, counterexample minimisation, and run archives with replay. The benchmark corpus and its measurements are part of the repository; they show useful cases, failures, and open questions rather than a general performance claim. See [Experiments & Results](https://github.com/bhogesararam23/aporia-engine/wiki/Experiments-and-Results) and [Limitations](https://github.com/bhogesararam23/aporia-engine/wiki/Limitations).

`TRUSTED` means no current evidence of a problem under the tested assumptions and evidence model. It does not mean proven correct.

## Start here

- [Architecture](https://github.com/bhogesararam23/aporia-engine/wiki/Architecture) — crates and execution flow
- [How APORIA Works](https://github.com/bhogesararam23/aporia-engine/wiki/How-APORIA-Works) — from model to findings
- [Aporia DSL](https://github.com/bhogesararam23/aporia-engine/wiki/Aporia-DSL) — the model language
- [Evidence Model](https://github.com/bhogesararam23/aporia-engine/wiki/Evidence-Model) — five channels, calibration, and fusion
- [Trust Atlas](https://github.com/bhogesararam23/aporia-engine/wiki/Trust-Atlas) — partitioning and labels
- [Adaptive Search](https://github.com/bhogesararam23/aporia-engine/wiki/Adaptive-Search) — where the evaluation budget goes
- [Counterexample Minimisation](https://github.com/bhogesararam23/aporia-engine/wiki/Counterexample-Minimisation) — reducing a finding
- [Archives and Replay](https://github.com/bhogesararam23/aporia-engine/wiki/Archives-and-Replay) — durable run records
- [Benchmarking](https://github.com/bhogesararam23/aporia-engine/wiki/Benchmarking) — corpus and measurement method
- [Experiments & Results](https://github.com/bhogesararam23/aporia-engine/wiki/Experiments-and-Results) — current measured results
- [Limitations](https://github.com/bhogesararam23/aporia-engine/wiki/Limitations) · [Roadmap](https://github.com/bhogesararam23/aporia-engine/wiki/Roadmap) · [FAQ](https://github.com/bhogesararam23/aporia-engine/wiki/FAQ)

To run the shipped front end, build from `software/` and use `cargo run --release -p aporia-cli -- run path/to/model.ap`. The command accepts a DSL model and reports an analysis; it does not create an archive or minimise findings. See the source [README](https://github.com/bhogesararam23/aporia-engine/blob/main/README.md) for build requirements and benchmark commands.

---

[Architecture](https://github.com/bhogesararam23/aporia-engine/wiki/Architecture) · [How APORIA Works](https://github.com/bhogesararam23/aporia-engine/wiki/How-APORIA-Works) · [FAQ](https://github.com/bhogesararam23/aporia-engine/wiki/FAQ)
