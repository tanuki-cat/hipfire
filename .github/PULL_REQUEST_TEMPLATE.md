## Summary

<one or two sentences: what changes, in behavioral terms>

## Which surface(s) does this touch?

Tick the surfaces this PR changes so a reviewer can match evidence to the claim map in `docs/VALIDATION.md`.

- [ ] **kernel** — `kernels/`, `crates/rdna-compute`, `crates/hipfire-dispatch`, `crates/hip-bridge`, `crates/saddle-core`
- [ ] **load** — `crates/hipfire-loader`, `crates/hipfire-daemon`, runtime load path (`model_load`, `hfq`, `loader_api`, `config`, `safetensors_source`, `weight_backend`, `multi_gpu`), arch `load*`/`weights*`/`carrier.rs`, `hipfire-config`, `hipfire-registry`, `registry/`, Cargo manifests
- [ ] **serve** — `crates/hipfire-engine`, `crates/hipfire-generate`, daemon slots/serve, runtime emit/eos/dflash/dspark/spec/reset/triattn
- [ ] **arch crate(s)**: <list, e.g. `hipfire-arch-qwen35`, `hipfire-arch-gemma4`, `hipfire-arch-lfm2moe`>
- [ ] `crates/hipfire-quantize` / quant formats (update `docs/quant-formats/qt-register.txt`)
- [ ] control plane — `hipfire-cli`, `hipfire-client`, `hipfire-tui`
- [ ] docs / CI / scripts only (no hardware route)
- [ ] **policy files** — `.github/workflows/`, `CODEOWNERS`, `scripts/hw-gate/`, `leanup-thresholds.txt`, `layering.txt`, `registry/` (always human-owned; automation must not merge these)

## Test plan

- [ ] `./scripts/no-gpu-ci.sh` passes locally for the changed CPU surface
- [ ] **Windows build changes:** I checked the ZIP and kernel pack results in [`windows-build`](workflows/windows-build.yml)
- [ ] `cargo build --release` clean
- [ ] `cargo test --lib --workspace` passes
- [ ] **load / serve / kernel changes:** I ran `python3 scripts/serve_harness.py --model <flagship artifact> --mode battery --out battery.json` on hardware myself and attached `battery.json` below. A `hipfire run` transcript is not evidence.
- [ ] I inspected loaded/bench/harness KV backend fields (`kv_backend`, `kv_backend_legacy`, `kv_backend_reason`); if any run used legacy, I disclose the `HIPFIRE_KV_BACKEND=legacy` token in this PR with whether it was explicit or automatic and the reason
- [ ] If perf-relevant: `./scripts/speed-gate.sh` within ±2% of locked baselines
- [ ] If this raises a ceiling in `scripts/leanup-thresholds.txt`, the commit message carries `RATCHET-RAISE: <metric> <old> -> <new>, traded for <reason>`

<details><summary>local serve_harness battery.json (load / serve / kernel changes)</summary>

```json
paste the harness --out JSON here (per-turn rows with assistant_content, attractor, empty, finish, expected_substrings), plus the artifact sha256 and daemon md5
```

</details>

## How this merges (direct review)

The maintainer reviews evidence for the surfaces you ticked. Use the local
routes in [`docs/VALIDATION.md`](../docs/VALIDATION.md) and attach the relevant
harness output, such as `serve_harness.py`, `redline_daemon_harness.py`, or
`test_kernels`. For Windows artifacts, include the workflow run.

## Architecture-trait change?

If this PR changes the `Architecture` trait surface in
`crates/hipfire-runtime/src/arch.rs`, note here. Trait changes ripple
to every arch crate.
