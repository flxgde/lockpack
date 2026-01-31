# lockpack

Extract and bundle npm dependencies from `package-lock.json` into a structured archive ready for upload to Artifactory or other package registries.

## Features

- **Extract all dependency types**: prod, dev, optional, and peer dependencies
- **Platform filtering**: Download only platform-specific packages you need (e.g., `linux-x64`)
- **Exclude patterns**: Skip packages matching glob patterns (e.g., `@types/*`)
- **Parallel downloads**: Configurable concurrent downloads for faster processing
- **Parallel reordering**: Multi-threaded file organization
- **Caching**: Resumes interrupted downloads without re-fetching
- **Archive verification**: Validates all packages are included in the final zip
- **Artifactory-ready structure**: Organizes packages in the format expected by npm registries

## Requirements

- **bash** (4.0+)
- **jq** - JSON processor
- **npm** - Node package manager
- **tar** - Archive utility
- **zip/unzip** - Archive utilities
- **python3** (macOS only, for millisecond timestamps)

### Install dependencies

**macOS:**
```bash
brew install jq
```

**Ubuntu/Debian:**
```bash
sudo apt-get install jq
```

**RHEL/CentOS:**
```bash
sudo yum install jq
```

## Installation

```bash
# Download the script
curl -O https://raw.githubusercontent.com/flxgde/lockpack/main/lockpack

# Make it executable
chmod +x lockpack

# Optionally move to PATH
sudo mv lockpack /usr/local/bin/
```

## Usage

```
Usage: lockpack -i <package-lock.json> [--out-dir <dir>] [-t <types>] [-d] [-p <threads>] [-v]
           [--platform <os-cpu>] [--exclude <pattern>] [--skip-reorder] [--skip-archive] [--no-delete]

  -i  Path to package-lock.json (required)
  --out-dir      Output directory (default: .package-lock-extractor)
  -t  Dependency types to include, comma-separated (default: all)
      Types: prod, dev, optional, peer, all
      Example: -t prod,dev
  -d, --dry-run    List packages by type without downloading
  -p  Number of parallel downloads/reorder threads (default: 3)
  -v, --verbose    Show detailed output instead of progress bar
  --platform     Target platform for optional deps (e.g., linux-x64, darwin-arm64)
                 Filters packages with os/cpu constraints. Use 'all' for all platforms.
  --exclude      Exclude packages matching pattern (glob-style, can be used multiple times)
                 Example: --exclude '@types/*' --exclude 'eslint-*'

  --skip-reorder   Skip reordering into Artifactory structure (implies --skip-archive)
  --skip-archive   Skip creating the final zip archive
  --no-delete      Keep intermediate files (downloads and reordered files)

  --version        Show version information
  --help           Show this help message
```

## Examples

### Basic usage

Extract all dependencies and create an archive:

```bash
lockpack -i package-lock.json
```

Output:
```
lockpack v1.0.0 - https://github.com/flxgde

1. Downloading 184 dependencies
  [########################################] 184/184 (100%)

2. Reordering dependencies
  [########################################] 184/184 (100%)

3. Packaging
  Verified: 184 packages in archive
  Created: myapp-1.0.0-dependencies.zip

Summary
  Packages:   184
  Download:   45.2s
  Reorder:    3.1s
  Archive:    1.2s
  Total:      49.5s

Done!
```

### Dry run

Preview what will be downloaded without actually downloading:

```bash
lockpack -i package-lock.json --dry-run
```

Output:
```
PROD:
  express@4.18.2
  lodash@4.17.21
  ...

DEV:
  typescript@5.0.0
  jest@29.5.0
  ...

OPTIONAL:
  fsevents@2.3.2
  ...

PEER:
  react@18.2.0
  ...

---
SUMMARY: prod=45 dev=120 optional=5 peer=14 excluded=0 total=184
```

### Filter by dependency type

Download only production dependencies:

```bash
lockpack -i package-lock.json -t prod
```

Download production and peer dependencies:

```bash
lockpack -i package-lock.json -t prod,peer
```

### Platform-specific dependencies

Download only packages for Linux x64:

```bash
lockpack -i package-lock.json --platform linux-x64
```

Common platform values:
- `linux-x64`, `linux-arm64`
- `darwin-x64`, `darwin-arm64` (macOS)
- `win32-x64`, `win32-arm64`

### Exclude packages

Exclude TypeScript type definitions:

```bash
lockpack -i package-lock.json --exclude "@types/*"
```

Multiple exclude patterns:

```bash
lockpack -i package-lock.json --exclude "@types/*" --exclude "eslint-*" --exclude "@babel/*"
```

### Increase parallelism

Use 10 parallel threads for faster downloads:

```bash
lockpack -i package-lock.json -p 10
```

### Custom output directory

Specify where to create the archive:

```bash
lockpack -i package-lock.json --out-dir ./build/artifacts
```

### Verbose output

Show detailed progress instead of progress bar:

```bash
lockpack -i package-lock.json -v
```

### Keep intermediate files

Keep downloaded tarballs and reordered structure (useful for debugging):

```bash
lockpack -i package-lock.json --no-delete
```

### Download only (skip reordering and archiving)

```bash
lockpack -i package-lock.json --skip-reorder
```

### Skip archiving (keep folder structure)

```bash
lockpack -i package-lock.json --skip-archive
```

## Output Structure

The archive contains packages organized in the Artifactory npm registry format:

```
myapp-1.0.0-dependencies.zip
├── express/-/express-4.18.2.tgz
├── lodash/-/lodash-4.17.21.tgz
├── @types/
│   └── node/-/node-18.0.0.tgz
├── @babel/
│   ├── core/-/core-7.21.0.tgz
│   └── parser/-/parser-7.21.0.tgz
└── ...
```

## Caching

Lockpack automatically caches downloaded packages. If the script is interrupted, re-running it will skip already downloaded packages:

```
1. Downloading 0 dependencies (184 already cached)
  All packages already downloaded
```

To force a fresh download, delete the `.package-lock-extractor` directory:

```bash
rm -rf .package-lock-extractor
```

## License

MIT License with Commons Clause

Permission is hereby granted, free of charge, to any person obtaining a copy of this software to use, copy, modify, merge, publish, and distribute for any purpose, including commercial use, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

**"Commons Clause" License Condition v1.0:**
The Software may not be sold, or included in any product or service that is sold, without explicit permission from the author.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.

## Author

[flxgde](https://github.com/flxgde)
