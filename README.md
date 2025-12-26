# Traylinx Scoop Bucket

This repository contains [Scoop](https://scoop.sh) manifests for installing Traylinx packages on Windows.

## Installation

1. **Install Scoop** (if not already installed):

   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
   ```

2. **Add this bucket**:

   ```powershell
   scoop bucket add traylinx https://github.com/traylinx/scoop-traylinx
   ```

3. **Install Traylinx CLI**:

   ```powershell
   scoop install traylinx
   ```

## Available Packages

| Package | Description | Version |
|---------|-------------|---------|
| `traylinx` | CLI for the Traylinx Agent Network | 0.2.1 |

## Usage

After installation, use the `tx` shortcut or `traylinx` command:

```powershell
tx init my-agent
tx run
tx --help
```

## Requirements

- Python 3.11+
- Docker (optional, for container commands)

## Updating

```powershell
scoop update traylinx
```

## Uninstalling

```powershell
scoop uninstall traylinx
```

## License

MIT License - Traylinx © 2025
