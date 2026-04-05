# Platform Support

## Feature Availability

| Feature | macOS | Linux | Windows |
|---------|-------|-------|---------|
| Core daemon | Yes | Yes | Yes |
| CLI (`cvg`) | Yes | Yes | Yes |
| Cockpit web UI | Yes | Yes | Yes |
| Desktop app (Tauri) | Yes (.dmg) | Yes (.AppImage/.deb) | Yes (.msi) |
| System tray icon | Yes | Yes | Yes |
| Service install | launchd | systemd | Manual (NSSM) |
| Auto-start on login | Yes | Yes | Manual |
| MLX local inference | Apple Silicon only | No | No |
| Keychain storage | Yes | No | No |
| Tailscale install | brew | curl script | Manual |
| Self-upgrade | Yes | Yes | Yes |
| Push-all fleet upgrade | Yes | Yes | Yes |

## macOS-Only Features

These features require macOS, specifically Apple Silicon (M1/M2/M3/M4):

- **MLX inference** — runs Qwen 7B Coder 4bit locally via mlx_lm
- **Keychain token storage** — Telegram bot tokens stored in macOS Keychain
- **launchd plist** — auto-generated service file

## Directory Paths

| Purpose | macOS | Linux | Windows |
|---------|-------|-------|---------|
| Data | ~/Library/Application Support/Convergio | ~/.local/share/convergio | %APPDATA%/Convergio |
| Config | ~/.convergio/config.toml | Same | Same |
| Env vars | ~/.convergio/env | Same | Same |
| Logs | /tmp/convergio-daemon.log | journalctl | Event Log |
| Service | ~/Library/LaunchAgents/com.convergio.daemon.plist | ~/.config/systemd/user/convergio.service | Registry |
| Backups | {data_dir}/backups/ | Same | Same |
| Database | {data_dir}/convergio.db | Same | Same |

## Binary Locations

After installation, the binary can be at:
- `/usr/local/bin/convergio` (system-wide)
- `/opt/homebrew/bin/convergio` (Homebrew on macOS)
- `~/.local/bin/convergio` (user-local on Linux)
- `%LOCALAPPDATA%\Convergio\convergio.exe` (Windows)

## Building from Source

### macOS

```bash
# Prerequisites
brew install rust

# Build
cd daemon && cargo build --release
```

### Linux

```bash
# Prerequisites (Ubuntu/Debian)
sudo apt install build-essential pkg-config libssl-dev

# Build
cd daemon && cargo build --release
```

### Windows

```bash
# Prerequisites: Visual Studio Build Tools + Rust
# Download from https://rustup.rs

# Build
cd daemon && cargo build --release
```

### Cross-Compilation (aarch64-linux)

```bash
cargo install cross --git https://github.com/cross-rs/cross
cross build --release --manifest-path daemon/Cargo.toml --target aarch64-unknown-linux-gnu
```
