---
id: how-to-run-examples
url: merger/python-net/how-to-run-examples
title: How to Run Examples
linkTitle: How to Run Examples
weight: 7
description: "Clone the GitHub examples repository, install the package, optionally apply a license, and run every documented GroupDocs.Merger for Python via .NET example: locally, in Docker, or on GitHub Actions."
keywords: run examples, examples repository, github, docker, dockerfile, CI, GitHub Actions, venv, virtual environment, run_all_examples, GROUPDOCS_LIC_PATH, GroupDocs.Merger, python
productName: GroupDocs.Merger for Python via .NET
hideChildren: False
toc: True
aliases:
    - /merger/python-net/getting-started/how-to-run-examples/
---

Every example of this documentation is in the [GroupDocs.Merger for Python via .NET](https://github.com/groupdocs-merger/GroupDocs.Merger-for-Python-via-.NET) repository on GitHub, as a script next to its input files. Clone it and run one example or all of them.

## Prerequisites

- [Python 3.6-3.14](https://www.python.org/downloads/), 64-bit. The package itself supports Python 3.5, but four of the examples use f-strings, which need 3.6.
- On Linux, ICU, fontconfig and the Microsoft core fonts (`libicu-dev libfontconfig1 ttf-mscorefonts-installer` on Debian and Ubuntu). On Windows and macOS, nothing else. See [System Requirements]({{< ref "merger/python-net/getting-started/system-requirements.md" >}}) for what each package is needed for. None of the examples opens a OneNote document, so none of them needs `libgdiplus`.
- Git, or download the repository as a ZIP file from GitHub.

## Get the code

```bash
git clone https://github.com/groupdocs-merger/GroupDocs.Merger-for-Python-via-.NET.git
cd ./GroupDocs.Merger-for-Python-via-.NET/Examples
```

## Project structure

```
Examples/
├── run_all_examples.py     # Runs every example and prints a pass/fail summary
├── _run_example.py         # Per-example wrapper (applies the license, reports evaluation-limit errors)
├── requirements.txt
├── _index/                 # The quick example of the documentation's home page
├── product-overview/       # The examples of the product overview
├── licensing/              # Set a license from a file, from a stream, or a metered license
├── getting-started/
│   ├── hello-world/        # Merge two PDF documents
│   ├── quick-start-guide/  # Merge, extract pages, split
│   └── use-cases/          # A billing consolidator, and merging images and archives
└── developer-guide/
    ├── merge/                        # Join documents of each format, and pages in any order
    ├── single-document-operations/   # Split, extract, remove, move, swap and rotate pages
    ├── security-operations/          # Add, change, check and remove passwords
    ├── import-documents/             # Embed documents as OLE objects or attachments
    ├── loading-documents/            # Load from disk, from a stream, with a password, with external resources
    ├── get-document-information/
    ├── get-supported-file-types/
    └── page-preview/
```

The folders follow this documentation: each page's examples are in the folder of that page, with the files they read.

## Set up

```bash
pip install -r requirements.txt
```

`requirements.txt` pins `groupdocs-merger-net==26.12.0`, which pip installs from PyPI with the wheel for your platform and the `groupdocs-shared-net` package it depends on.

To run the examples without the evaluation limits, apply a license. The simplest way is the `GROUPDOCS_LIC_PATH` environment variable, which the package applies at the first call into the engine:

{{< tabs "set-license" >}}
{{< tab "Windows" >}}
```ps
$env:GROUPDOCS_LIC_PATH = "C:\path\to\GroupDocs.Merger.lic"
```
{{< /tab >}}
{{< tab "Linux / macOS" >}}
```bash
export GROUPDOCS_LIC_PATH=/path/to/GroupDocs.Merger.lic
```
{{< /tab >}}
{{< /tabs >}}

Without a license the suite still runs, in evaluation mode: only the first three pages of a document are processed, and every result carries an evaluation notice (see [Licensing and Evaluation]({{< ref "merger/python-net/getting-started/licensing-and-subscription.md" >}})). Each example runs in its own subprocess, through `_run_example.py`, which reports an example stopped by an evaluation limit as a note rather than a failure.

## Run the examples

Run the full suite, which prints a pass/fail summary at the end:

```bash
python run_all_examples.py
```

You can also run a single example from its folder. Each example uses paths relative to its own folder, and writes its results next to the script:

```bash
cd getting-started/hello-world
python hello_world.py
```

## Run with Docker

The repository ships a `Dockerfile` that builds a Linux image with Python 3.13, the system packages the library needs on Linux (ICU, fontconfig and the Microsoft core fonts), and the package installed from PyPI. Build it from the repository root:

```bash
# Build the image
docker build -t merger-examples .

# Run unlicensed (evaluation mode)
docker run --rm merger-examples

# Run with a license mounted from the host
docker run --rm \
    -v /path/to/license:/lic:ro \
    -e GROUPDOCS_LIC_PATH=/lic/GroupDocs.Merger.lic \
    merger-examples
```

## Continuous integration

The `.github/workflows/run-examples.yml` workflow runs the full suite on `ubuntu-latest` with Python 3.13, without a license. It runs on every push and pull request to the default branch, and on demand (Actions > Run Examples > Run workflow). The `Dockerfile` above reproduces the same run locally.

## Troubleshooting

- **"Couldn't find a valid ICU package"**, with the Python process ending abruptly (Linux): install ICU (`libicu-dev` on Debian and Ubuntu). Do not set `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT`.
- **`MissingDependencyException` naming `libaspose.slides.drawing.capi`** in a presentation example (Linux): install fontconfig (`libfontconfig1`).
- **`FileCorruptedException` in the EPUB example** (Linux, no fonts installed): install fonts. `libfontconfig1` brings the DejaVu fonts, and `ttf-mscorefonts-installer` gives results the layout they have on Windows.
- **`LicenseError` at the first call**: `GROUPDOCS_LIC_PATH` names a file that is missing, expired or for another product. The message gives the reason.
- **Evaluation marks in the output**: results of at most three pages, carrying the notice "Created with evaluation version of GroupDocs.Merger". Apply a license (see above); a free 30-day [temporary license](https://purchase.groupdocs.com/temporary-license) is available.
- **Anything else**: post on the [free support forum](https://forum.groupdocs.com/c/merger) or see [Technical Support]({{< ref "merger/python-net/technical-support" >}}).

## Contribute

If you would like to add or improve an example, we encourage you to contribute to the project. All examples in this repository are open source and can be freely used in your own applications. Fork the repository, edit the source code, and open a pull request.
