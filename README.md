<p align="center"><img src="logo.svg" width="96" alt="copier-bin logo"></p>

# copier-bin

Single-file builds of [Copier](https://github.com/copier-org/copier), unmodified, one per machine type.
Each file holds its own Python, so a machine needs no Python, pip or uv to run it.
They are made with [pex](https://github.com/pex-tool/pex) `--scie eager` from Copier's published wheels, pinned by hash, by Neev's `ci/copier-build.sh`.

Neev pins these files by URL and sha256 (its `plugin/vendor/multitool.lock.json`) for its setup and its tests.

Each release is tagged with the Copier version it holds (`v9.19.1`), and lists the files' sha256 in `SHA256SUMS`.

Copier is MIT-licensed, copyright Juan-Pablo Scaletti and Copier's contributors: see `LICENSE`.
This repo is not part of the Copier project.
