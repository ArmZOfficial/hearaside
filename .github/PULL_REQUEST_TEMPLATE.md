## Summary

<!-- Briefly describe what this PR changes and why. -->

- Related issue / plan task (e.g. `R5.3`, `O1.1`, `#12`):

## Type of Change

- [ ] Bug fix
- [ ] New feature
- [ ] Rust migration (`rust/`)
- [ ] Documentation / Localization
- [ ] CI / Build / Tooling

## Verification

- [ ] C++ build & tests pass (`.\build.ps1 -Test`) — *if C++/CMake touched*
- [ ] Rust checks pass (`cargo test --workspace --locked`, `cargo clippy --workspace --all-targets --locked -- -D warnings`, `cargo fmt --all -- --check`, `cargo deny --locked check licenses bans sources`) — *if `rust/` touched*
- [ ] Web tests pass (`cd web/site && npm test`) — *if `web/` touched*
- [ ] Updated relevant `docs/PLAN-*.md` status table (if applicable)

## Real-Time Audio Safety Checklist (if touching audio callbacks)

- [ ] No locks / mutexes on the audio thread
- [ ] No heap allocations / deallocations on the audio thread
- [ ] No logging, file I/O, or blocking syscalls on the audio thread
- [ ] No secrets, tokens, or proprietary SDK files committed
