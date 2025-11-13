# kero.sh

A package manager for Bash scripts, similar to Composer or npm, but focused on Bash utilities and scripts.

## Features

- **Dependency Management**: Install and manage Bash script dependencies from GitHub, GitLab, or local paths
- **Version Control**: Semantic versioning support with constraints (^, ~, exact versions)
- **Lock File**: Reproducible installations with `kero.lock` including MD5SUM and SHA verification
- **Security**: Server fingerprint verification to prevent MITM attacks
- **Platform Requirements**: Specify minimum shell versions (bash, zsh)
- **Development Dependencies**: Separate production and development dependencies
- **Global Installation**: Install packages globally for system-wide access
- **Controlled Execution**: Run scripts in controlled environments with automatic dependency loading
- **Autoload**: Generate autoload files for easy script inclusion

## Installation

### Quick Install

```bash
curl -fsSL https://kero.sh/install | bash
```

### Manual Install

1. Download the `kero` script
2. Make it executable: `chmod +x kero`
3. Add to PATH: `export PATH="$HOME/.kero/bin:$PATH"`

## Quick Start

```bash
# Initialize a new project
kero init

# Add a dependency
kero add github.com/user/repo

# Install all dependencies
kero install

# Run a script
kero run test

# Show dependency tree
kero check
```

## Commands

### `kero init [name]`
Create a new manifest file (`kero.yml`) with example dependencies and informative comments.

### `kero add <url|repo|path> [version]`
Add and download a dependency. Automatically detects source type (GitHub, GitLab, or local).

### `kero install [--dev|--no-dev]`
Install all dependencies declared in the manifest. Generates `kero.lock` with MD5SUM and SHA verification.

### `kero install -g <package>`
Install a package globally in `~/.kero/lib/vendor/`.

### `kero list`
List all installed dependencies with their status.

### `kero check`
Show a graphical dependency tree (similar to Terraform providers).

### `kero update`
Update all dependencies according to version constraints.

### `kero remove <name>`
Remove a dependency from the manifest and optionally delete its directory.

### `kero run <script-name|vendor-path> [--clean-env] [--safe-mode] [args...]`
Run a script in a controlled environment:
- Automatically loads all versioned dependencies
- Exports environment variables from manifest
- Loads autoload file if exists
- `--clean-env`: Clean environment before exporting manifest variables
- `--safe-mode`: Restrict execution to declared paths only

### `kero autoload`
Generate `kero.auto.inc.sh` with includes from dependencies and local `lib/` directory.

### `kero show [package]`
Show information about installed packages.

### `kero validate`
Validate the manifest file structure and syntax.

### `kero outdated`
Show a table of outdated packages with available versions.

### `kero global <package>`
Alias for `kero install -g <package>` - install package globally.

### `kero help`
Show help message.

### `kero about`
Show version and project information.

## Manifest Format

The `kero.yml` manifest file supports:

```yaml
name: "my-project"
version: "1.0.0"
description: "Project description"
author: "Author Name"
license: "MIT"

# Installation directory (default: "./vendor")
install_path: "./vendor"

# Production dependencies
dependencies:
  - name: "user/repo"
    version: "^1.2"
    source: "github"

# Development dependencies
dev-dependencies:
  - name: "user/test-utils"
    version: "*"
    source: "github"

# Shell version requirements
platform:
  bash: ">=4.0"
  zsh: ">=5.0"

# Scripts that can be run with 'kero run <name>'
scripts:
  test: "./scripts/test.sh"
  build: "./scripts/build.sh"

# Environment variables to export
env:
  APP_ENV: "production"
  DEBUG: "false"

# Hooks
hooks:
  postinstall: "./scripts/setup.sh"

# Autoload patterns (default: "src/*")
autoload: "src/*"
```

## Lock File

The `kero.lock` file contains:
- Exact versions installed
- MD5SUM of each dependency directory
- SHA commit/tag of each dependency
- Server fingerprints for security verification
- Installation timestamps

## Directory Structure

kero.sh follows the GNU Filesystem Hierarchy Standard (FHS):

### Global Installation (`~/.kero/`)

```
~/.kero/
├── bin/          # Executables (kero script)
├── lib/          # Libraries
│   └── vendor/  # Globally installed packages
├── share/        # Shared data files, templates
├── etc/          # Configuration files
│   ├── credentials          # Repository credentials (plain text)
│   └── kero.global.yml     # Global manifest
├── var/          # Variable data
│   ├── .last_update_check  # Update check cache
│   └── .credentials.tmp    # Temporary files
└── man/          # Manual pages and documentation
```

### Project Structure

For local projects, dependencies are installed in `./vendor/` by default (configurable via `install_path` in `kero.yml`).

The lock file `kero.lock` is generated in the project root directory.

## Security

- **Server Fingerprint Verification**: Detects changes in server identity (MITM protection)
- **MD5SUM Verification**: Ensures dependency integrity
- **Safe Mode**: Restrict script execution to declared paths
- **Credentials**: Stored in `~/.kero/etc/credentials` (plain text - user is warned)

## Compatibility

- **macOS**: Full support
- **Ubuntu/Debian**: Full support
- **CentOS/RHEL**: Full support
- **Windows**: Support via Git Bash, WSL, or MSYS2
- **Shells**: bash 4+ and zsh

## Examples

### Basic Usage

```bash
# Initialize project
kero init

# Add dependencies
kero add caherrera/shell-helpers
kero add gitlab.com/user/bash-utils

# Install
kero install

# Run a script
kero run test
```

### Global Installation

```bash
# Install globally
kero global caherrera/shell-helpers

# Use globally installed package
kero run shell-helpers/log "Hello world"
```

### Development Dependencies

```bash
# Add dev dependency
kero add --dev caherrera/shellunittest

# Install without dev dependencies
kero install --no-dev
```

## License

MIT License

## Author

Carlos Herrera

## Homepage

https://kero.sh

