# Text2SQL Product

Independent SPTorch ecosystem product repository. This repo contains the production Text2SQL service layer and CLI runtime, while the SPTorch framework is consumed as a Git dependency.

## Layout

- `text2sql/`: product service crate (`sptorch-text2sql-service`) for schema discovery, RAG prompt assembly, SQL constraints, and server APIs.
- `cli-text2sql/`: product runtime binary (`sptorch-text2sql`) that wires the service layer to SPTorch training/inference capabilities.

## Commands

```powershell
cargo metadata --no-deps
cargo check --workspace
cargo test --workspace
cargo run --release -p sptorch-text2sql -- query "How many employees are there?"
```

## Framework Dependency

The product depends on the framework through:

```toml
sptorch = { git = "https://github.com/hjd92215202/sptorch.git", branch = "main" }
```

After SPTorch framework crates are published, this can be pinned to a crates.io version or a fixed Git revision.
