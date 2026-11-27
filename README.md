# Development environment for chisel book

A Visual Studio Code Dev Container for running the examples from
[*Digital Design with Chisel*, Sixth Edition](https://github.com/schoeberl/chisel-book)
by Martin Schoeberl. The book's repository is included as a Git submodule
(`chisel-book`, tracking the upstream `master` branch).

The submodule follows `master`, not the `v6.0` tag, because:

- `master` already uses Chisel 6.5.0 in `build.sbt`, so you don't need to edit it.
- `master` fixes the `WildcatTop.scala` build problem that `v6.0` has with
  Chisel 6.5.

## What's in the container

Defined in [.devcontainer/Dockerfile](.devcontainer/Dockerfile) and
[.devcontainer/devcontainer.json](.devcontainer/devcontainer.json):

| Tool | Version / source |
|---|---|
| Base image | `mcr.microsoft.com/devcontainers/base:ubuntu-24.04` |
| JDK | Eclipse Temurin 17 |
| sbt | launcher from the sbt apt repo (the project's sbt version is set in `project/build.properties`) |
| scala-cli | latest release |
| Verilator, Z3 | Ubuntu packages |
| TeX Live, latexmk | Ubuntu packages, for building the book PDF and slides |

VS Code extensions: Metals, Scala syntax, Verilog-HDL, and
[Surfer](https://surfer-project.org/) (waveform viewer).

### Made with Claude Code

The `.devcontainer` files (`Dockerfile`, `devcontainer.json`) and this README
were written with [Claude Code](https://claude.com/claude-code), Anthropic's AI
coding assistant, and then reviewed and tested by hand.

## Requirements

- Docker
- VS Code with the **Dev Containers** extension
- An x86_64 host (the scala-cli binary in the Dockerfile is the x86_64 build)

## Getting started

1. Clone with the submodule:

   ```bash
   git clone --recurse-submodules https://github.com/masatakak/chisel-book-dev.git
   ```

   If you already cloned without it, run `git submodule update --init`.

2. Open the folder in VS Code and run **Dev Containers: Reopen in Container**.
   The first build takes a while (TeX Live is large). When it finishes,
   `postCreateCommand` prints the versions of Java, sbt, scala-cli, Verilator
   and pdflatex.

3. Pin the project's sbt version (see below).

To move the submodule to the latest upstream `master` later:

```bash
git submodule update --remote chisel-book
```

## Pinning sbt to 1.10

The `chisel-book` repository doesn't track `project/build.properties`. When
that file is missing, the sbt launcher from apt (2.x) creates it with its own
version, so the project ends up running on sbt 2.x. This environment uses
sbt 1.10, which is what Chisel 6.5 and chiseltest 6.0 were made for. Create the
file before you run sbt for the first time:

```bash
cd chisel-book
mkdir -p project
echo "sbt.version=1.10.11" > project/build.properties
```

If sbt already created the file with 2.x, overwrite it as shown above. Then run
`sbt shutdown` to stop the old sbt 2 server, and run **Metals: Import build**
in VS Code.

## Usage

Run these inside `chisel-book/`:

```bash
sbt test                      # run all tests
sbt "testOnly ArbiterTest"    # run one test class
sbt "runMain <main class>"    # generate Verilog
make book                     # build chisel-book.pdf
make all                      # test, gencode, figures, book, slides
```

`testOnly` takes the class name, not the file name. The book's classes have no
package, so you don't need a package prefix.

## License

The files in this repository are licensed under the
[Apache License 2.0](LICENSE).

This license does not apply to the `chisel-book` submodule. The submodule
doesn't copy the book's files into this repository. It only points to a commit
in the [upstream repository](https://github.com/schoeberl/chisel-book), by
Martin Schoeberl. The upstream repository has no LICENSE file. The book text
itself (`chisel-book.tex`) says it is licensed under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). For the
license of the example code, check the upstream repository.
