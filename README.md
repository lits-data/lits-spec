# LiTS - Lightweight Time Series Format

LiTS is a compact binary format for time-series data, designed to be encoded directly on microcontrollers with a few kB of RAM (e.g. running Zephyr RTOS) and to be sent over constrained networks (e.g. as CoAP payload) or stored in flash memory.

Main features:

- Delta-of-delta encoded timestamps and delta encoded values with run-length encoding, so that regularly sampled and slowly changing data needs only a fraction of a byte per sample
- Byte-aligned encoding with optional bit-packed groups for noisy signals
- Integers with base-2 or base-10 scaling factor, booleans, floats, doubles and UTF-8 strings
- Missing values, vectors (multiple channels with a shared timestamp) and metadata like name and unit
- Independent blocks with CRC in files, so that data can be recovered from corrupted files or after a power loss

This repository contains the specification of the format as Internet-Draft in [draft/draft-jaeger-lits.md](draft/draft-jaeger-lits.md) and test vectors for implementations.

## Status

The specification is a work in progress and has not been submitted to the IETF yet. It may still change.

- `draft/`: format specification (Internet-Draft)
- `test-vectors/`: reference inputs and expected output for testing implementations, see [test-vectors/README.md](test-vectors/README.md)

Implementations:

- [lits-rs](https://github.com/lits-data/lits-rs): Rust reference implementation (library, CSV conversion tool and benchmark), which also generates the test vectors
- [lits-zephyr](https://github.com/lits-data/lits-zephyr): C encoder for microcontrollers as Zephyr module

## Internet-Draft

The Internet-Draft is written in Markdown for [kramdown-rfc](https://github.com/cabo/kramdown-rfc) and converted to the RFC text and HTML format with [xml2rfc](https://github.com/ietf-tools/xml2rfc). Building requires Ruby with Bundler and Python 3:

    make -C draft

The Makefile installs both tools into `build/draft/` on first use (the gems with Bundler, xml2rfc in a Python venv), with the versions pinned in `draft/Gemfile.lock` and `draft/requirements.txt`. The output is written to `build/draft/draft-jaeger-lits.txt` and `.html`. The references are downloaded from the IETF bibliography server during the build, so network access is needed.

The GitHub workflow `.github/workflows/draft.yml` builds the draft on every change in `draft/` and provides the output as artifact. Changes on `main` are also published to GitHub Pages (HTML version as index page, text version as `draft-jaeger-lits.txt`).

## License

The test vectors in `test-vectors/` are licensed under the [BSD 3-Clause License](LICENSE), which is the license used by the IETF Trust for code components in IETF documents.

The Internet-Draft in `draft/` is subject to the rights and restrictions of the IETF Trust (BCP 78) once it is submitted to the IETF.
