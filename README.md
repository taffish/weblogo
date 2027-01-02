# WebLogo

WebLogo turns sequence alignments and motif matrices into sequence logos.

WebLogo is developed by the [WebLogo project](https://github.com/gecrooks/weblogo). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `weblogo` · `3.9.0-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/weblogo/3.9.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/weblogo) and [GHCR](https://github.com/taffish/weblogo/pkgs/container/weblogo).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Web Interface](#web-interface) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**WebLogo 3.9.0** provides `weblogo` for command-line plots and an optional web server. Select `transformseq` after the launcher for alignment transformations. Use `-f` with that helper because its standard-input handling is unreliable. The image uses **Python 3.11.15** and includes `gs` and `pdf2svg` for output conversion.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install weblogo 3.9.0-r1
```

## Quick Start

Place a FASTA alignment named `alignment.fa` in a writable directory and choose a new output path for `logo.pdf`.

```sh
taf-weblogo-v3.9.0-r1 weblogo -f alignment.fa -F pdf -o logo.pdf
```

Open `logo.pdf` to inspect the sequence logo.

## Usage

Use `weblogo` with `-F` to choose the output format or `transformseq` to reverse or complement an alignment.

WebLogo's default CLI reads an alignment or motif matrix and writes a logo. EPS
is the default output format.

```bash
taf-weblogo -- -f alignment.fa --sequence-type dna -F png -o logo.png
```

The explicit command-mode form is equivalent and is useful when you want to make
the upstream executable name visible:

```bash
taf-weblogo weblogo -f alignment.fa -F pdf -o logo.pdf
```

For stdin/stdout workflows:

```bash
taf-weblogo -- -F eps < alignment.fa > logo.eps
```

WebLogo also installs `transformseq`, a helper for alignment transformations:

```bash
taf-weblogo transformseq -f alignment.fa --reverse -o reversed.fa
taf-weblogo transformseq -f alignment.fa --complement -o complement.fa
```

Use `-f/--fin` with `transformseq`; in WebLogo 3.9.0 its stdin path is less
robust than the main `weblogo` command because the input reader expects a
seekable file.

### Included Runtime

The image includes:

- WebLogo 3.9.0 from the PyPI wheel.
- `transformseq` from the same upstream package.
- Python 3.11 with pinned `numpy`, `scipy`, `importlib-resources`,
  `importlib-metadata`, and `zipp`.
- Ghostscript and `pdf2svg` for bitmap/vector conversion.
- Basic fonts for robust Ghostscript rendering.
- The upstream README, citation file, changelog, license, and `cap.fa` example
  under `/opt/weblogo/share/`.

### TAFFISH help

```sh
taf-weblogo-v3.9.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/weblogo/3.9.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Web Interface

For the optional local web interface, map `127.0.0.1:8080` to container port `8080` and use `-- --serve --port 8080`. Open [the local page](http://127.0.0.1:8080/).

### Optional Browser Server

WebLogo includes a small local browser UI:

```bash
TAFFISH_CONTAINER_BACKEND=docker \
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:8080:8080" \
taf-weblogo -- --serve --port 8080
```

Then open:

```text
http://127.0.0.1:8080/
```

For a remote server, create an SSH tunnel first:

```bash
ssh -L 8080:127.0.0.1:8080 user@server
```

The server mode is optional and intended for local or tunneled interactive use.
It is not configured as a persistent public service. Prefer binding the host
port to `127.0.0.1` on shared machines, and press Ctrl-C in the terminal to stop
the session.

## Inputs and Outputs

### Output Formats

The image includes the dependencies needed for WebLogo's common rendering
formats:

- `eps`, `logodata`, and `csv` are generated directly by WebLogo.
- `png`, `png_print`, `pdf`, and `jpeg` use Ghostscript.
- `svg` uses Ghostscript plus `pdf2svg`.

Smoke tests generate EPS, PNG, PDF, and SVG from a tiny DNA alignment and check
that the output files have the expected markers.

## Technical Details

Release: [v3.9.0-r1](https://github.com/taffish/weblogo/tree/v3.9.0-r1) · [Package manifest](https://github.com/taffish/weblogo/blob/feec7c30ceab332e8d643182aeb84e270e40ddc0/taffish.toml) · Image: `ghcr.io/taffish/weblogo:3.9.0-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for WebLogo 3.9.0, a sequence logo generator for biological
sequence alignments and motif/count matrices.

</details>

<details>
<summary>Package Identity</summary>

- Package: `weblogo`
- Version: `3.9.0-r1`
- Command: `taf-weblogo`
- Image: `ghcr.io/taffish/weblogo:3.9.0-r1`
- Kind: `tool`
- Native platforms: `linux/amd64`, `linux/arm64`
- Upstream: [gecrooks/weblogo](https://github.com/gecrooks/weblogo)
- Upstream version: `3.9.0`
- Upstream license: MIT

</details>

<details>
<summary>Installation notes and alternatives</summary>

```bash
taf install weblogo
```

After installation, check the installed command:

```bash
taf-weblogo --help
```

</details>

<details>
<summary>Boundaries</summary>

This app does not provide a managed public WebLogo service, authentication, TLS,
or persistent server lifecycle. The optional `--serve` mode is just upstream
WebLogo running inside the TAFFISH container.

The `--upload URL` option may fetch remote input and therefore depends on
network access. It is packaged but intentionally not used in smoke tests.

</details>

<details>
<summary>Reproducibility Notes</summary>

- WebLogo is installed from the PyPI `weblogo==3.9.0` wheel.
- The PyPI wheel SHA256 is
  `d497171d45b1b25441cb079e098656e4caa70a032e3570db58a88d3465c27650`.
- The PyPI source distribution SHA256 is
  `4ea9138b56e55c9adc3b52a2ad950deafba29db96a89f9c8e2d27555f194ba76`.
- Runtime Python dependencies are pinned in the Dockerfile.
- Smoke tests verify versions, help text, Python imports, Ghostscript/pdf2svg,
  real logo generation, `transformseq`, and the local browser server startup.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Upstream

- Source: <https://github.com/gecrooks/weblogo>
- Tag: <https://github.com/gecrooks/weblogo/tree/3.9.0>
- PyPI: <https://pypi.org/project/weblogo/3.9.0/>
- Documentation: <https://weblogo.readthedocs.io/>
- License: MIT
- Citation: Crooks GE, Hon G, Chandonia JM, Brenner SE. WebLogo: A sequence
  logo generator. Genome Research 14, 1188-1190 (2004).
- DOI: <https://doi.org/10.1101/gr.849004>
- PMID: 15173120

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
