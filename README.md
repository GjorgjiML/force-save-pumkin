# force-save-pumkin

Pumpkin plugin that adds a **/save** command to force-save all world and player data to disk without stopping the server.

- **Command:** `/save`
- **Permission:** `force_save:save` (default: ops only, level 1+)
- Only operators (and console/RCON) can run the command.

## Build

Requires a [Pumpkin](https://docs.pumpkinmc.org/) server. This plugin uses the `Server::force_save_all()` API. Build with:

```bash
cargo build --release
```

Then copy `target/release/libforce_save.so` into your server's `plugins/` directory.

## Building inside Pumpkin

Alternatively, place this crate in your Pumpkin workspace `plugin-src/force_save/` and use path dependencies in `Cargo.toml`:

```toml
pumpkin = { path = "../../pumpkin", default-features = false }
pumpkin-util = { path = "../../pumpkin-util" }
```

Add to the workspace `Cargo.toml`:

```toml
"plugin-src/force_save",
```

Build:

```bash
cargo build -p force_save --release
```

## License

MIT
