# Open Song Timeline Format — OSTF 2.3.0

> [!IMPORTANT]
> **The current OSTF specification and SDK documentation have moved.**
>
> The [official Open Song Timeline Format repository](https://github.com/yoh-nak/Open-Song-Timeline-Format) is the permanent home for OSTF 6.0 and later. The specification, schemas, SDKs, developer documentation, and examples will continue to be maintained together in that repository. Future specification and SDK releases will also be published there.
>
> - [Find the current OSTF specification](https://github.com/yoh-nak/Open-Song-Timeline-Format#specification-and-demo-songs)
> - [Explore the OSTF SDK and developer documentation](https://github.com/yoh-nak/Open-Song-Timeline-Format#specification-and-developer-resources)
> - [Browse official specification and SDK releases](https://github.com/yoh-nak/Open-Song-Timeline-Format/releases)
>
> This page remains available as a historical reference for **OSTF 2.3.0**, including its format specification, manual, samples, and validation tools.

## ☕ Support OSTF on Buy Me a Coffee

**[Buy me a coffee to support OSTF development](https://buymeacoffee.com/yohsukenak)**

If OSTF helps you share song structures, exchange musical data across applications, or build your own music tools, consider supporting its independent development. Your contribution helps fund ongoing work on the open specification, SDKs, illustrated guides, and runnable examples.

## About OSTF 2.3.0

GitHub-ready standalone OSTF 2.3.0 release package. All example songs are `.ostf` files. No compatibility testing with external OSTF devices is required or claimed.

**Start here:** [Full manual](docs/COMPLETE_MANUAL.md) · [Full parameter reference](docs/PARAMETER_REFERENCE.md) · [Format specification](docs/FORMAT_SPECIFICATION.md) · [Sample index](samples/INDEX.md) · [Release notes](docs/RELEASE_NOTES.md).

## Validate

```sh
python -m pip install -r requirements.txt
python ostf23_validate.py samples/*.ostf
python tools/verify_release.py
```

**Note:** This release defines bounded conformance, not a fully normative MIDI/chord/lyric event vocabulary. All additional music fields are opaque and must be preserved by transformations claiming lossless support.

**License:** Apply a license chosen by the repository owner prior to public release. This package does not impose an unrequested license.
