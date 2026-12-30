# gha-ps5-payload-dev-toolchain

GitHub Action that sets up the [PS5 payload SDK](https://github.com/ps5-payload-dev/pacbrew-repo)
and the LLVM it needs, in the versions a project pins with
[ps5-payload-dev-toolchain](https://github.com/igorwojda/ps5-payload-dev-toolchain).
It runs the project's `ps5toolchainw`, caches the download between runs, and
sets `PS5_PAYLOAD_SDK` for the rest of the job.

## Usage

The project needs `ps5toolchainw` and `ps5-payload-dev-toolchain.properties`
committed ([how](https://github.com/igorwojda/ps5-payload-dev-toolchain#add-it-to-a-project)).

```yaml
jobs:
  build:
    runs-on: ubuntu-24.04   # or macos-15
    steps:
      - uses: actions/checkout@v7
      - uses: igorwojda/gha-ps5-payload-dev-toolchain@v1
      - run: make
```

The first run downloads the SDK and LLVM and caches them, keyed by the
properties file. Later runs restore them in a few seconds. A version change in
the properties file downloads the new versions once.

A self-hosted runner that keeps `~/.ps5-payload-sdk` between jobs skips the
cache: when the folder already holds the SDK and LLVM the properties file pins
(the same checks `ps5toolchainw` makes, not just that the folder exists), the
action logs `Using the preinstalled PS5 payload SDK ...` and neither restores,
installs nor saves anything. So the SDK is not stored a second time in the
repository's actions cache.

After the action, every step has:

| Variable | Value |
| :--- | :--- |
| `PS5_PAYLOAD_SDK` | The SDK. Its `bin/` holds `prospero-clang`, `prospero-cmake` and the rest. |
| `LLVM_CONFIG` | The `llvm-config` the SDK's tools run. |
| `PATH` | Homebrew's `bin` added on macOS, where the SDK finds `ld.lld`. |
| `LD_LIBRARY_PATH` | LLVM's libraries added on Ubuntu. |

## Inputs

| Input | Default | What it does |
| :--- | :--- | :--- |
| `working-directory` | `.` | Folder that holds `ps5toolchainw` and the properties file. |
| `cache` | `true` | `false` downloads the SDK and LLVM on every run. |
| `token` | `${{ github.token }}` | Token for GitHub's API, which the wrapper reads a checksum from. |

## Outputs

| Output | Value |
| :--- | :--- |
| `sdk` | Path of the PS5 payload SDK. |
| `cache-hit` | `true` when the SDK and LLVM came from the cache or were already on the runner. |
| `preinstalled` | `true` when the runner already had the pinned SDK and LLVM, so the cache was not used. |

## Runners

Linux runners (Ubuntu, or any other Linux in a container) and macOS runners.
On macOS, LLVM comes from Homebrew and is not cached; the SDK is.

## Releases

Every merge to `dev` publishes a new patch release. After publication, the
workflow advances `main` to the exact versioned commit. Use `@v1` for updates
within that major version, or pin the full commit SHA for a fixed version.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
