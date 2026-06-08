taf-weblogo 3.9.0-r1

TAFFISH wrapper for WebLogo 3.9.0, a sequence logo generator for DNA, RNA,
protein alignments, and motif/count matrices.

Usage:
  taf-weblogo [TAF-APP-OPTION]
  taf-weblogo -- [WEBLOGO-ARGS...]
  taf-weblogo weblogo [WEBLOGO-ARGS...]
  taf-weblogo transformseq [TRANSFORMSEQ-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show the TAFFISH package version
  --compile        Print the generated runner
  --               Stop parsing TAFFISH wrapper options

Upstream help:
  taf-weblogo -- --help
  taf-weblogo -- --version
  taf-weblogo transformseq --help

Create logos:
  taf-weblogo -- -f alignment.fa --sequence-type dna -F png -o logo.png
  taf-weblogo weblogo -f alignment.fa -F pdf -o logo.pdf
  taf-weblogo weblogo -f motif.transfac -D transfac -F svg -o logo.svg

Default stdin/stdout use:
  taf-weblogo -- -F eps < alignment.fa > logo.eps

Transform alignments:
  taf-weblogo transformseq -f alignment.fa --reverse -o reversed.fa
  taf-weblogo transformseq -f alignment.fa --complement -o complement.fa

Common weblogo options:
  -f, --fin FILE             Input alignment or matrix file; default stdin
  -o, --fout FILE            Output file; default stdout
  -D, --datatype FORMAT      Input format: fasta, clustal, transfac, table,
                             array, genbank, msf, nbrf, nexus, phylip,
                             stockholm, intelligenetics
  -F, --format FORMAT        Output: eps, png, png_print, pdf, jpeg, svg,
                             logodata, csv
  -A, --sequence-type TYPE   protein, rna, or dna
  -a, --alphabet ALPHABET    Explicit alphabet, for example AGTC
  -U, --units UNIT           bits, nats, digits, probability, kT, kJ/mol,
                             kcal/mol
  --composition COMP.        Background composition
  --reverse                  Reverse sequences before logo generation
  --complement               Complement nucleic sequences
  --revcomp                  Reverse-complement nucleic sequences
  --color-scheme NAME        Built-in color scheme
  --color COLOR SYMBOLS TEXT Add custom symbol color
  --title TEXT               Logo title
  --fineprint TEXT           Fine print text

Optional browser server:
  TAFFISH_CONTAINER_BACKEND=docker \
  TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:8080:8080" \
  taf-weblogo -- --serve --port 8080

  Open:
    http://127.0.0.1:8080/

  For a remote server, tunnel the port first:
    ssh -L 8080:127.0.0.1:8080 user@server

Packaged commands:
  weblogo       WebLogo 3.9.0 command-line interface and optional server
  transformseq  Alignment transformation helper from WebLogo
  gs            Ghostscript, required for PNG, PDF, and JPEG rendering
  pdf2svg       Required for SVG rendering
  python        Python 3.11 runtime with numpy, scipy, importlib-resources,
                and importlib-metadata

Notes:
  - This app calls weblogo by default.
  - The -- form is convenient because most weblogo calls start with options.
    Explicit command mode, taf-weblogo weblogo ..., is equivalent and makes
    helper-command use clearer.
  - transformseq should be used with -f/--fin for input files; its stdin path
    is not as robust as weblogo's stdin path in WebLogo 3.9.0.
  - EPS output is the default and does not need Ghostscript conversion.
  - PNG, PNG_PRINT, PDF, and JPEG use Ghostscript. SVG uses Ghostscript plus
    pdf2svg. These dependencies are included and covered by smoke tests.
  - --upload URL may access the network and is not used by smoke tests.
  - --serve is an optional local browser UI, not a persistent public service.
    Prefer host 127.0.0.1 port binding on shared machines. Press Ctrl-C in the
    terminal to stop it.

Container:
  image: ghcr.io/taffish/weblogo:3.9.0-r1
  supported native platforms: linux/amd64, linux/arm64
  supported backends: apptainer, podman, docker

License:
  TAFFISH app packaging: Apache-2.0.
  Upstream software: MIT, with individual source-file notices retained by the
  upstream distribution.
  Bundled components, data, models, and external resources keep their own
  license terms.

Upstream:
  project: WebLogo
  source:  https://github.com/gecrooks/weblogo
  tag:     https://github.com/gecrooks/weblogo/tree/3.9.0
  pypi:    https://pypi.org/project/weblogo/3.9.0/
  docs:    https://weblogo.readthedocs.io/
  paper:   https://doi.org/10.1101/gr.849004
