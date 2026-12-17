# zanij design notes

These design notes explain why zanij keeps its section score report sorted, small and free of runtime dependencies.

Covers section score for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Inline tables cannot span multiple lines in TOML 1.0, so this case is handled explicitly.
