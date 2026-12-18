# Installing hgit-native

**Released (latest: v1.9.1).** [GitHub Releases](https://github.com/VectorSophie/hgit-native/releases)
carries pre-built Windows/macOS/Linux binaries, and `choco install
hgit-native` is approved on the Chocolatey community feed; macOS and Linux
(x86_64) have a Homebrew formula in the `VectorSophie/hgit` tap. You can also
build from source, below. [`docs/STATUS.md`](docs/STATUS.md) is the source
of truth for progress.

## Install

| Platform | Channel |
|---|---|
| Windows | `choco install hgit-native`, or download `hgit.exe` from a [release](https://github.com/VectorSophie/hgit-native/releases) |
| macOS | `brew install VectorSophie/hgit/hgit-native`, or download the `mac-amd64` (Intel) or `mac-arm64` (Apple Silicon) archive from a release |
| Debian / Ubuntu | download the `linux-amd64` archive from a release (or use the Homebrew formula on Linux x86_64); `.deb`/apt not yet packaged. Linux arm64: build from source with `go install` until a release includes a `linux-arm64` archive (added to the release workflow after v1.9.1) |
| Any | `go install github.com/VectorSophie/hgit-native/cmd/hgit@latest` (Go 1.26+) |

**The Chocolatey package name is `hgit-native`** (`hgit` was already taken by
the original TempleOS project's own Chocolatey package); **the installed
command is `hgit`**, not `hgit-native` - there is no `hgit-native` binary or
alias, only the one command. The same holds for the Homebrew formula
`hgit-native`.

**hgit-native or hgit?** Install hgit-native unless you specifically want the
original TempleOS program running in a VM. The TempleOS project's own
packages (Homebrew formula `hgit`, Chocolatey `hgit`, its `.deb`) also install
a command named `hgit`, so install only one of the two: the Homebrew formulas
declare `conflicts_with` each other.

```sh
choco install hgit-native
hgit help
hgit version
```

`hgit version` reports two separate things, on purpose: this build's own
release version, and the TempleOS contract release it has verified
byte-for-byte parity with - these are not the same number and are never
merged into one line. `hgit help`/`hgit version` are the canonical commands;
`-h`/`--help` happen to work too (an artifact of Go's `flag` package, which
always intercepts them, not a deliberate GNU-style alias this project adds
elsewhere), while `--version` deliberately does not exist as a flag - this
CLI's own grammar is bare subcommands throughout (`hgit help`, `hgit
version`, `hgit bundle create`, ...), matching the original TempleOS
`Hgit("help")`/`Hgit("version")` calling convention it ports, and a
`--version` flag would sit awkwardly next to that rather than improve it.

## Building from source

Needs Go 1.26 or newer and git.

```sh
git clone --recurse-submodules https://github.com/VectorSophie/hgit-native.git
cd hgit-native
go build -o hgit ./cmd/hgit
./hgit help
```

The `--recurse-submodules` flag matters: the `contract/` folder holds the
format spec and the golden fixtures the port is tested against (and its
absence will fail `go test ./...`, though it is not needed just to build
`cmd/hgit`).

## Looking for the TempleOS version?

The original hgit, which runs inside TempleOS, has its own install guide and a
ready-to-run VM bundle:
<https://github.com/VectorSophie/hgit/blob/main/INSTALL.md>.
