Create `.cargo\config.toml`
Add:
```toml
[target.'cfg(all(windows, target_env = "msvc"))']
rustflags = ["-C", "target-feature=+crt-static"]
```

`.vscode/settings.json` 
Add:
```json
{
    "rust-analyzer.cargo.targetDir": null,
    "rust-analyzer.linkedProjects": [
        "aoc-2026/Cargo.toml"
    ]
}
```

When building run the cargo command:
`cargo build --release --all-targets --manifest-path .\aoc-2026\Cargo.toml`