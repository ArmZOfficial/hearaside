# Contributing to HEARASIDE

Thank you for your interest in contributing to **HEARASIDE**! Whether you are fixing a bug, porting a module to Rust, improving documentation, or testing DAW compatibility, contributions are welcome.

For active roadmap tracking and current handoff state, see:
- [`docs/PLAN-rust-migration.md`](docs/PLAN-rust-migration.md) — C++/JUCE → Rust migration plan and phase status table (`R0–R9`)
- [`docs/PLAN-oss-ecosystem.md`](docs/PLAN-oss-ecosystem.md) — Open-source launch, `crates.io` extraction & community growth plan (`O0–O5`)
- [`docs/HANDOFF.md`](docs/HANDOFF.md) — Current open tasks and collaborator handoff notes
- [`docs/PLAN-v2-realtime-karaoke.md`](docs/PLAN-v2-realtime-karaoke.md) & [`docs/PLAN-karaoke-exe.md`](docs/PLAN-karaoke-exe.md) — Real-time karaoke & desktop client plans

---

## Branching & Pull Request Workflow

1. **Never commit directly to `main`:** Create a feature or fix branch from `main` (or the relevant parent branch, such as `rs/*` for Rust migration phases).
2. **Never force-push shared branches:** Coordinate before rewriting history on any branch used by others, and prefer `merge` over `rebase` when syncing shared work.
3. **Keep status tables up to date:** When completing a planned task, update its row in the relevant `docs/PLAN-*.md` status table.
4. **Open a Pull Request for review:** Always open a PR against `main` (or the parent feature branch) and have it reviewed before merging. Do not reuse closed PR branches for unrelated work.
5. **Web deployments:** `web/site` deploys exclusively from the `production` branch (CI ignores `main` and PRs).

---

## Real-Time Audio Thread Rules (Strict)

Inside real-time audio callbacks (`processBlock`, `HubEngine::process*`, `FriendReader::pull`, ASIO buffer switches, and their Rust equivalents):

- **No locks / mutexes** (`std::mutex`, `CriticalSection`, `RwLock`, etc.)
- **No heap allocations or deallocations** (`new`, `malloc`, `Vec` growth, `String` creation)
- **No logging, file I/O, or blocking syscalls**

Use lock-free ring buffers, atomics, and pre-allocated buffers initialized during `prepareToPlay` / setup. Verify zero allocations with the RT safety test suite (`rt_safety` in Rust, `--rt-audit` in C++).

---

## Building & Running Tests

### C++ / JUCE (Windows)

```powershell
.\scripts\fetch-deps.ps1
.\build.ps1 -Test
```

### Rust Workspace (`rust/`)

```powershell
cd rust
cargo test --workspace --locked
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo fmt --all -- --check
cargo deny --locked check licenses bans sources
```

### Web (`web/site`)

```powershell
cd web/site
npm ci
npm test
```

### Never Commit Generated or Proprietary Files

Do **not** commit:
- `external/JUCE/`, `build/`, `dist/`, `rust/target/`
- Proprietary SDKs (such as Steinberg VST2 SDK)

---

## Security & Secrets

- Never commit API keys, tokens, private keys, `.env` files, or credentials to git.
- For security issues, follow [`SECURITY.md`](SECURITY.md) instead of opening a public issue.

---

## Code of Conduct

All contributors are expected to follow our [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).
