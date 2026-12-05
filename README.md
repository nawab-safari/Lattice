# AetherLattice (`lattice`)

Context-Aware Network State & Logic Enumeration Framework (CLI-first, Rust).

## Feature Status
- **Implemented**: `system` (`doctor`, `info`, `completion`), `scope` (`init`, `validate`, `show`, `add-target`, `list`, `explain`), `graph` (`stats`, `devices`, `services`, `relationships`, `query`, `path`, `neighborhood`, `export` JSON/CSV/GEXF, `validate`, `migrate`), `snapshot` (`create`, `list`, `show`, `diff`, `prune`, `restore-model`), `evidence` (`list`, `show`, `verify` SHA-256, `redact`), `intelligence` (`analyze`), `investigate` (`list`, `show`, `run`, `close`), `pdef` (`init`, `validate`, `lint`).
- **Partial**: `discover` (`import` JSON/CSV works; `inventory` validates scope without live scanning), `observe` (`replay` supports JSON event arrays; binary PCAP/PCAPNG is not implemented), `twin` (`build`, `inspect`, `simulate`, `scenario-validate` model node/edge/trust changes), `report` (`build` supports JSON and HTML; PDF/CSV are not implemented).
- **Simulated**: `protocol` (`test` and `fingerprint` operate on `local://` definition-based fixtures; live network protocol testing is not enabled).

## Build & Test
```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
cargo build --release
```

## Example Usage
```bash
lattice system doctor --verbose
lattice scope init --output ./scope.yaml
lattice scope validate --file ./scope.yaml
lattice scope explain --target 127.0.0.1:25 --file ./scope.yaml
```

## Exit Codes
- `0`: Success
- `1`: General application error
- `2`: Invalid command or arguments
- `3`: Authorization or scope denied
- `4`: Dependency or platform unavailable
- `5`: Network or operation timeout
- `6`: Partial results
- `7`: Data validation or migration failure
- `8`: Cancelled by user
