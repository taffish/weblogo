# taf-weblogo

TAFFISH wrapper for WebLogo 3.9.0, a sequence logo generator for biological
sequence alignments and motif/count matrices.

## Package Identity

- Package: `weblogo`
- Version: `3.9.0-r1`
- Command: `taf-weblogo`
- Image: `ghcr.io/taffish/weblogo:3.9.0-r1`
- Kind: `tool`
- Native platforms: `linux/amd64`, `linux/arm64`
- Upstream: [gecrooks/weblogo](https://github.com/gecrooks/weblogo)
- Upstream version: `3.9.0`
- Upstream license: MIT

## Installation

```bash
taf install weblogo
```

You can also run the versioned wrapper produced by `taf publish` directly:

```bash
taf-weblogo --help
```

## Usage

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

## Output Formats

The image includes the dependencies needed for WebLogo's common rendering
formats:

- `eps`, `logodata`, and `csv` are generated directly by WebLogo.
- `png`, `png_print`, `pdf`, and `jpeg` use Ghostscript.
- `svg` uses Ghostscript plus `pdf2svg`.

Smoke tests generate EPS, PNG, PDF, and SVG from a tiny DNA alignment and check
that the output files have the expected markers.

## Optional Browser Server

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

## Included Runtime

The image includes:

- WebLogo 3.9.0 from the PyPI wheel.
- `transformseq` from the same upstream package.
- Python 3.11 with pinned `numpy`, `scipy`, `importlib-resources`,
  `importlib-metadata`, and `zipp`.
- Ghostscript and `pdf2svg` for bitmap/vector conversion.
- Basic fonts for robust Ghostscript rendering.
- The upstream README, citation file, changelog, license, and `cap.fa` example
  under `/opt/weblogo/share/`.

## Boundaries

This app does not provide a managed public WebLogo service, authentication, TLS,
or persistent server lifecycle. The optional `--serve` mode is just upstream
WebLogo running inside the TAFFISH container.

The `--upload URL` option may fetch remote input and therefore depends on
network access. It is packaged but intentionally not used in smoke tests.

## Reproducibility Notes

- WebLogo is installed from the PyPI `weblogo==3.9.0` wheel.
- The PyPI wheel SHA256 is
  `d497171d45b1b25441cb079e098656e4caa70a032e3570db58a88d3465c27650`.
- The PyPI source distribution SHA256 is
  `4ea9138b56e55c9adc3b52a2ad950deafba29db96a89f9c8e2d27555f194ba76`.
- Runtime Python dependencies are pinned in the Dockerfile.
- Smoke tests verify versions, help text, Python imports, Ghostscript/pdf2svg,
  real logo generation, `transformseq`, and the local browser server startup.

## Upstream

- Source: <https://github.com/gecrooks/weblogo>
- Tag: <https://github.com/gecrooks/weblogo/tree/3.9.0>
- PyPI: <https://pypi.org/project/weblogo/3.9.0/>
- Documentation: <https://weblogo.readthedocs.io/>
- License: MIT
- Citation: Crooks GE, Hon G, Chandonia JM, Brenner SE. WebLogo: A sequence
  logo generator. Genome Research 14, 1188-1190 (2004).
- DOI: <https://doi.org/10.1101/gr.849004>
- PMID: 15173120
