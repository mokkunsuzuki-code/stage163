# MIT License © 2025 Motohiro Suzuki

# QSP Stage163 – Interoperability Validation

Stage163 demonstrates that independent QSP implementations
produce identical verification results across programming languages.

## What Stage163 Proves

- Python and Rust implementations behave identically
- Verification output is fully deterministic
- Results are reproducible locally and in CI environments
- QSP is implementable in a language-independent manner

## Structure

- `interop/`        – Python reference harness (Stage162)
- `interop_rust/`   – Rust implementation (Stage163)
- `tests/vectors/`  – Shared test vectors

## How to Run (Rust)

```bash
cargo run -- --vectors ../tests/vectors/stage161_vectors.json --case-index 0
Interoperability Check
bash
コードをコピーする
# Rust output
cargo run -- --vectors ../tests/vectors/stage161_vectors.json --case-index 0 > rust_out.json

# Python output
PYTHONPATH=. python interop/run_python.py \
  --vectors tests/vectors/stage161_vectors.json \
  --case-index 0 > py_out.json

# Verify equivalence
diff py_out.json rust_out.json
No output from diff means full interoperability success.

Status
✅ Stage163 Complete
➡ Ready for Stage164 (Normative Specification + Threat Model)

License
MIT License © 2025 Motohiro Suzuki