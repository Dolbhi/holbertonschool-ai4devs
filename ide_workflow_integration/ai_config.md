Setup `.copilot_settings.yaml` with the recommended Rust setup:
- rustfmt for consistent formatting.
- The crate’s Cargo.toml edition rather than imposing one edition across projects.
- Clippy for Rust-specific linting.
- Idiomatic ownership and borrowing, with unnecessary cloning avoided.
- Result and ? for recoverable errors; avoiding unwrap and expect in production code.
- Minimal, safety-documented unsafe code.
- Focused tests run with cargo test.
- This file uses a project-specific format; I found no repository documentation showing that Copilot automatically loads it.