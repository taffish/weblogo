FROM python:3.11-slim-bookworm

ARG WEBLOGO_VERSION=3.9.0
ARG WEBLOGO_WHEEL_SHA256=d497171d45b1b25441cb079e098656e4caa70a032e3570db58a88d3465c27650
ARG WEBLOGO_SDIST_SHA256=4ea9138b56e55c9adc3b52a2ad950deafba29db96a89f9c8e2d27555f194ba76
ENV DEBIAN_FRONTEND=noninteractive
ENV PIP_DISABLE_PIP_VERSION_CHECK=1
ENV PIP_NO_CACHE_DIR=1
ENV PYTHONNOUSERSITE=1

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            ca-certificates \
            curl \
            file \
            fonts-dejavu-core \
            fonts-liberation2 \
            ghostscript \
            pdf2svg; then \
        break; \
      fi; \
      if [ "$attempt" = "5" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    python -m pip install --upgrade pip "setuptools==75.8.2" wheel; \
    python -m pip install --only-binary=:all: \
      "numpy==1.26.4" \
      "scipy==1.13.1" \
      "importlib-resources==6.5.2" \
      "importlib-metadata==8.7.0" \
      "zipp==3.21.0"; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://files.pythonhosted.org/packages/ee/67/9e35f467ad85ed68f9e779afe98b19eb2d94cd8a258f903a5daf40ddc8ad/weblogo-${WEBLOGO_VERSION}-py3-none-any.whl" \
      -o "/tmp/weblogo-${WEBLOGO_VERSION}-py3-none-any.whl"; \
    echo "${WEBLOGO_WHEEL_SHA256}  /tmp/weblogo-${WEBLOGO_VERSION}-py3-none-any.whl" | sha256sum -c -; \
    python -m pip install --no-deps "/tmp/weblogo-${WEBLOGO_VERSION}-py3-none-any.whl"; \
    python -m pip check; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://files.pythonhosted.org/packages/5b/1d/16a2eb0c61e84afb0591c236fabdc76ab034eeda2340d6e9f12ddcce104b/weblogo-${WEBLOGO_VERSION}.tar.gz" \
      -o /tmp/weblogo.tar.gz; \
    echo "${WEBLOGO_SDIST_SHA256}  /tmp/weblogo.tar.gz" | sha256sum -c -; \
    mkdir -p /tmp/weblogo-source /opt/weblogo/share/doc/weblogo /opt/weblogo/share/licenses/weblogo /opt/weblogo/share/testdata; \
    tar -xzf /tmp/weblogo.tar.gz -C /tmp/weblogo-source --strip-components=1; \
    cp -a /tmp/weblogo-source/README.md /opt/weblogo/share/doc/weblogo/README.md; \
    cp -a /tmp/weblogo-source/PKG-INFO /opt/weblogo/share/doc/weblogo/PKG-INFO; \
    cp -a /tmp/weblogo-source/CITATION.cff /opt/weblogo/share/doc/weblogo/CITATION.cff; \
    cp -a /tmp/weblogo-source/changelog.txt /opt/weblogo/share/doc/weblogo/changelog.txt; \
    cp -a /tmp/weblogo-source/LICENSE /opt/weblogo/share/licenses/weblogo/LICENSE; \
    cp -a /tmp/weblogo-source/cap.fa /opt/weblogo/share/testdata/cap.fa; \
    { \
      printf "upstream_repo=https://github.com/gecrooks/weblogo\n"; \
      printf "upstream_tag=%s\n" "${WEBLOGO_VERSION}"; \
      printf "pypi_package=weblogo==%s\n" "${WEBLOGO_VERSION}"; \
      printf "pypi_wheel_sha256=%s\n" "${WEBLOGO_WHEEL_SHA256}"; \
      printf "pypi_sdist_sha256=%s\n" "${WEBLOGO_SDIST_SHA256}"; \
      printf "python=3.11\n"; \
      printf "ghostscript=Debian bookworm package\n"; \
      printf "pdf2svg=Debian bookworm package\n"; \
    } > /opt/weblogo/share/doc/weblogo/source.txt; \
    rm -rf /tmp/weblogo-source "/tmp/weblogo-${WEBLOGO_VERSION}-py3-none-any.whl" /tmp/weblogo.tar.gz

RUN set -eux; \
    weblogo --version 2>&1 | grep -Fx "WebLogo ${WEBLOGO_VERSION}" >/dev/null; \
    transformseq --version 2>&1 | grep -Fx "1.0.0" >/dev/null; \
    weblogo --help 2>&1 | grep -F "Format of output: eps" >/dev/null; \
    transformseq --help 2>&1 | grep -F "Multiple sequence alignment output format" >/dev/null; \
    python -c 'import importlib.metadata as md; assert md.version("weblogo") == "3.9.0"; import weblogo, numpy, scipy, importlib_resources, importlib_metadata; print("weblogo-runtime-ok")' | grep -F "weblogo-runtime-ok" >/dev/null; \
    gs --version >/dev/null; \
    pdf2svg 2>&1 | grep -F "Usage" >/dev/null

RUN set -eux; \
    tmp=/tmp/taf-weblogo-build; \
    rm -rf "${tmp}"; \
    mkdir -p "${tmp}"; \
    printf '%s\n' '>s1' 'ACGTACGA' '>s2' 'ACGTTCGA' '>s3' 'ACGTACCA' > "${tmp}/seq.fa"; \
    weblogo -f "${tmp}/seq.fa" --sequence-type dna --title "TAF WebLogo smoke" -F eps -o "${tmp}/logo.eps"; \
    grep -F "%%Creator:      WebLogo 3.9.0" "${tmp}/logo.eps" >/dev/null; \
    weblogo -f "${tmp}/seq.fa" --sequence-type dna -F png -o "${tmp}/logo.png"; \
    file "${tmp}/logo.png" | grep -F "PNG image data" >/dev/null; \
    weblogo -f "${tmp}/seq.fa" --sequence-type dna -F pdf -o "${tmp}/logo.pdf"; \
    file "${tmp}/logo.pdf" | grep -F "PDF document" >/dev/null; \
    weblogo -f "${tmp}/seq.fa" --sequence-type dna -F svg -o "${tmp}/logo.svg"; \
    grep -F "<svg" "${tmp}/logo.svg" >/dev/null; \
    transformseq -f "${tmp}/seq.fa" --reverse -o "${tmp}/reverse.fa"; \
    grep -F "AGCATGCA" "${tmp}/reverse.fa" >/dev/null; \
    rm -rf "${tmp}"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=weblogo
