---
id: agents-and-llm-integration
url: merger/python-net/agents-and-llm-integration
title: Agents and LLM Integration
linkTitle: Agents and LLMs
description: "GroupDocs.Merger for Python via .NET is AI agent and LLM friendly — machine-readable documentation, an MCP server, AGENTS.md shipped inside the pip package, and runnable code examples for AI-driven document assembly pipelines."
weight: 9
keywords: AI, LLM, agent, MCP, machine-readable, documentation, Claude, GPT, Copilot, AGENTS.md, document merge, split, pipeline, GroupDocs.Merger
productName: GroupDocs.Merger for Python via .NET
hideChildren: False
toc: True
---

## AI agent and LLM friendly

GroupDocs.Merger for Python via .NET is designed to work seamlessly with AI agents, LLMs, and automated code generation tools. The library ships machine-readable documentation in multiple formats — including an `AGENTS.md` file inside the pip package itself — so that AI assistants can discover and use the API without manual guidance.

## MCP server

GroupDocs provides an [MCP (Model Context Protocol) server](https://docs.groupdocs.com/mcp) that enables LLMs to query the documentation on demand instead of loading it all at once. This saves tokens and lets your AI assistant fetch only the information it needs for the current task.

To connect your AI tool to the MCP server, add the GroupDocs endpoint to your MCP configuration:

{{< tabs "mcp-setup" >}}
{{< tab "Claude Code / Claude Desktop" >}}
```json
// Claude Code:    ~/.claude/settings.json (or project .mcp.json)
// Claude Desktop: ~/Library/Application Support/Claude/claude_desktop_config.json
{
  "mcpServers": {
    "groupdocs-docs": {
      "url": "https://docs.groupdocs.com/mcp"
    }
  }
}
```
{{< /tab >}}
{{< tab "Cursor" >}}
```json
// .cursor/mcp.json in your project root
{
  "mcpServers": {
    "groupdocs-docs": {
      "url": "https://docs.groupdocs.com/mcp"
    }
  }
}
```
{{< /tab >}}
{{< tab "VS Code Copilot" >}}
```json
// .vscode/mcp.json in your project root
{
  "servers": {
    "groupdocs-docs": {
      "url": "https://docs.groupdocs.com/mcp"
    }
  }
}
```
{{< /tab >}}
{{< tab "Generic MCP" >}}
```json
// Any MCP-compatible client
{
  "mcpServers": {
    "groupdocs-docs": {
      "url": "https://docs.groupdocs.com/mcp"
    }
  }
}
```
{{< /tab >}}
{{< /tabs >}}

See [https://docs.groupdocs.com/mcp](https://docs.groupdocs.com/mcp) for full setup instructions and the list of available tools.

## AGENTS.md — built into the package

The `groupdocs-merger-net` pip package includes an `AGENTS.md` file at `groupdocs/merger/AGENTS.md`. AI coding assistants that scan installed packages (such as Claude Code, Cursor, GitHub Copilot) can automatically discover the API surface, usage patterns, and troubleshooting tips.

After installing the package, locate the file with:

```bash
pip show -f groupdocs-merger-net | grep AGENTS
```

The full content of that file is reproduced in the [AGENTS.md reference](#agentsmd-reference) section below.

## Machine-readable documentation

Every documentation page is available as a plain Markdown file that AI tools can fetch and process directly:

| Resource | URL |
|---|---|
| Full documentation (single file) | `https://docs.groupdocs.com/merger/python-net/llms-full.txt` |
| Full documentation (all products) | `https://docs.groupdocs.com/llms-full.txt` |
| Individual page (any page) | Append `.md` to the page URL, e.g. `https://docs.groupdocs.com/merger/python-net.md` |
| Quick start guide | `https://docs.groupdocs.com/merger/python-net/getting-started/quick-start-guide.md` |
| API reference | `https://reference.groupdocs.com/merger/python-net/` |

### How to use with AI tools

Point your AI assistant to the full documentation file for comprehensive context:

```
Fetch https://docs.groupdocs.com/merger/python-net/llms-full.txt and use it
as a reference for GroupDocs.Merger for Python via .NET API.
```

Or reference individual pages for focused tasks:

```
Read https://docs.groupdocs.com/merger/python-net/getting-started/quick-start-guide.md
and help me merge two PDF files in Python.
```

## Why GroupDocs.Merger is a good building block for AI document pipelines

AI document pipelines often need to assemble, restructure, or subset documents before feeding them to a model or storing them in a vector database. GroupDocs.Merger covers these structural manipulation steps:

- **Merge multiple PDFs** — consolidate retrieved or generated report sections into a single document for archiving or further processing.
- **Extract a page subset** — pull the relevant pages from a large source document to reduce the context window needed by a downstream model.
- **Split** — divide a large document into page-level chunks for per-chunk embedding or classification.
- **Rotate / reorder** — normalise page orientation before OCR or vision-model ingestion.

A typical AI pipeline step that merges several PDFs and then extracts a focused subset:

{{< tabs "ai-pipeline-example" >}}
{{< tab "ai_document_pipeline.py" >}}
```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import ExtractOptions

def assemble_and_subset_pdfs():
    """Merge multiple PDF sections, then extract a focused page subset
    for downstream AI processing (embedding, classification, etc.)."""

    # Step 1: Merge three PDF sections into one consolidated document
    with Merger("./section_intro.pdf") as merger:
        # Append the methodology section
        merger.join("./section_methods.pdf")
        # Append the results section
        merger.join("./section_results.pdf")
        # Save the consolidated document
        merger.save("./consolidated.pdf")

    # Step 2: Extract only the pages relevant to the AI task (pages 2-4)
    with Merger("./consolidated.pdf") as merger:
        # Keep only pages 2, 3, and 4 — discard boilerplate intro/conclusion
        merger.extract_pages(ExtractOptions([2, 3, 4]))
        # Save the focused subset ready for embedding or LLM ingestion
        merger.save("./ai_input_subset.pdf")

if __name__ == "__main__":
    assemble_and_subset_pdfs()
```
{{< /tab >}}
{{< tab "section_intro.pdf" >}}
{{< tab-text >}}
`section_intro.pdf` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/agents-and-llm-integration/section_intro.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "section_methods.pdf" >}}
{{< tab-text >}}
`section_methods.pdf` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/agents-and-llm-integration/section_methods.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "section_results.pdf" >}}
{{< tab-text >}}
`section_results.pdf` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/agents-and-llm-integration/section_results.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}

For end-to-end examples covering every documented scenario — including merging by format, splitting, security, and page-level operations — see the [Developer Guide]({{< ref "merger/python-net/developer-guide" >}}). Every code block on those pages has a runnable counterpart in the [examples repository](https://github.com/groupdocs-merger/GroupDocs.Merger-for-Python-via-.NET).

## AGENTS.md reference

The content below is the same `AGENTS.md` file that ships inside the `groupdocs-merger-net` package. Copy it into your project as `AGENTS.md` or point your AI assistant to this page.

````markdown
# GroupDocs.Merger for Python via .NET -- AGENTS.md

> Instructions for AI agents working with this package.

Join documents into one, split a document into several, and extract, remove, move, swap or rotate pages -- Word, Excel, PowerPoint, PDF, Visio, OneNote, OpenDocument, eBook, web, image, text and archive formats, without Microsoft Office or any other software installed. Add, change or remove passwords, change page orientation, render page previews to files or memory, and join or split documents from the shell with the `groupdocs-merger` command.

## Install

```bash
pip install groupdocs-merger-net
```

**Python**: 3.5 - 3.14 (pip 20.3+) | **Platforms**: Windows x64, Linux x64 (glibc 2.27+), macOS 12+ (x64, ARM64)

pip also installs `groupdocs-shared-net`, which holds the modules every GroupDocs Python package shares. For an offline install, download both wheels and install them together: `pip install --no-index --find-links <folder> groupdocs-merger-net`.

## Resources

| Resource | URL |
|---|---|
| Documentation | https://docs.groupdocs.com/merger/python-net/ |
| LLM-optimized docs | https://docs.groupdocs.com/merger/python-net/llms-full.txt |
| API reference | https://reference.groupdocs.com/merger/python-net/ |
| Code examples | https://docs.groupdocs.com/merger/python-net/developer-guide/ |
| Release notes | https://releases.groupdocs.com/merger/python-net/release-notes/ |
| PyPI | https://pypi.org/project/groupdocs-merger-net/ |
| Free support forum | https://forum.groupdocs.com/c/merger/ |
| Temporary license | https://purchase.groupdocs.com/temporary-license |

## MCP Server

If your environment has MCP configured, you can connect your AI tool to the GroupDocs documentation server for on-demand API lookups:

```json
{
  "mcpServers": {
    "groupdocs-docs": {
      "url": "https://docs.groupdocs.com/mcp"
    }
  }
}
```

Works with Claude Code (`~/.claude/settings.json`), Cursor (`.cursor/mcp.json`), VS Code Copilot (`.vscode/mcp.json`), and any MCP-compatible client. If MCP is unavailable, fall back to the LLM-optimized docs URL above and this file -- both are shipped inside the wheel.

To let an agent merge documents and extract pages on the user's machine instead, with nothing uploaded, see the GroupDocs.Merger MCP server: https://docs.groupdocs.com/merger/mcp/

## Imports

```python
from groupdocs.merger import (
    License, Metered, Merger, MergerSettings,
)
from groupdocs.merger.domain import FileType
from groupdocs.merger.domain.options import (
    # Join
    JoinOptions, PageJoinOptions, ImageJoinOptions, ImageJoinMode,
    WordJoinOptions, WordJoinMode, PdfJoinOptions,
    SpreadsheetJoinOptions, SpreadsheetJoinMode, SpreadsheetSheetMatching,
    # Split
    SplitOptions, SplitMode, TextSplitOptions, TextSplitMode,
    # Page operations
    ExtractOptions, RemoveOptions, SwapOptions, MoveOptions,
    RotateOptions, RotateMode, OrientationOptions, OrientationMode, RangeMode,
    # Security
    AddPasswordOptions, UpdatePasswordOptions, PdfSecurityOptions, PdfSecurityPermissions,
    # Load / save / preview
    LoadOptions, SaveOptions, PdfSaveOptions, PreviewOptions, PreviewMode,
)
from groupdocs.merger.domain.result import IDocumentInfo, IPageInfo
from groupdocs.merger.exceptions import (
    GroupDocsMergerException, FileCorruptedException, FileTypeNotSupportedException,
    IncorrectPasswordException, PasswordRequiredException, MissingDependencyException,
)
from groupdocs.merger.logging import ConsoleLogger
```

## Load + Operate + Save (the core workflow)

`Merger` is the entry point. The flow is always: **open → one or more operations → `save()`**. Operations change the document in memory, so you can chain several before a single `save`. Use `Merger` as a context manager so the document is released.

```python
from groupdocs.merger import Merger

with Merger("document1.docx") as merger:
    merger.join("document2.docx")        # append a second DOCX
    merger.save("merged.docx")           # write the result
```

**Merger constructor.** `Merger(file_path)` or `Merger(stream)`, optionally with `LoadOptions` and `MergerSettings`: `Merger(file_path, LoadOptions("password"))`, `Merger(stream, LoadOptions(FileType.PDF), MergerSettings())`. `LoadOptions` has no constructor without arguments: give it a password, a `FileType`, or both.

**`merger.save(file_path_or_stream[, save_options])`** writes the current state to disk or a stream. A relative path is relative to the working directory. Saving does not consume the `Merger` — you may continue operating and save again.

## Operations

### Merge / join documents

`join` appends another document to the one already loaded. The documents should share a format family (DOCX+DOCX, PDF+PDF, …); several formats can also be joined into a PDF, XPS, DOC or DOCX document (see the "Cross-format merge" columns of [supported formats](https://docs.groupdocs.com/merger/python-net/getting-started/supported-document-formats/)). Pass a path or a binary stream; optional `*JoinOptions` tune the result.

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PageJoinOptions, WordJoinOptions, WordJoinMode

with Merger("source.docx") as merger:
    merger.join("appendix.docx")                                  # whole document
    merger.join("notes.docx", PageJoinOptions([1, 3]))            # only pages 1 and 3
    merger.save("combined.docx")

# Word-specific: continuous join, no section breaks
with Merger("a.docx") as merger:
    wj = WordJoinOptions()
    wj.mode = WordJoinMode.CONTINUOUS
    merger.join("b.docx", wj)
    merger.save("continuous.docx")
```

**Images join only with `ImageJoinOptions`**, SVG included: `merger.join("b.png", ImageJoinOptions(FileType.PNG, ImageJoinMode.VERTICAL))` stacks them, `HORIZONTAL` places them side by side. Without it the join raises "Requested join operation is not supported for the '.png' image type with undefined ImageJoinOptions". `PdfJoinOptions` exposes `use_bookmarks` / `preserve_accessibility`.

**Spreadsheets** add each joined workbook's worksheets by default. To append its rows below the data instead:

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import SpreadsheetJoinMode, SpreadsheetJoinOptions

options = SpreadsheetJoinOptions()
options.mode = SpreadsheetJoinMode.ROWS   # default: SpreadsheetJoinMode.WORKSHEETS
options.skip_rows = 1                     # each joined workbook's header row

with Merger("sales-january.xlsx") as merger:
    merger.join("sales-february.xlsx", options)
    merger.save("sales.xlsx")
```

`options.sheet_matching` pairs the worksheets: `SpreadsheetSheetMatching.BY_INDEX` (the default: the n-th worksheet onto the n-th) or `FIRST_SHEET_ONLY`.

### Split a document

`split` writes each part through a path template or a callback. `{0}` in the template, like the `number` a callback gets, is the page number with `SplitMode.PAGES`, and the part's index, from 0, with `SplitMode.INTERVAL` and in both modes of `TextSplitOptions` (measured on 26.11.0: `TextSplitMode.LINES` with `[2, 4]` writes `_0` = line 2 and `_1` = line 4). `SplitOptions` works for paged documents; `TextSplitOptions` splits plain text by lines or intervals. A relative template is relative to the working directory.

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import SplitOptions, SplitMode

with Merger("multipage.pdf") as merger:
    # one output file per listed page
    merger.split(SplitOptions("page_{0}.pdf", [1, 3, 5]))

with Merger("multipage.pdf") as merger:
    # a new file at pages 2 and 4: part_0 = page 1, part_1 = pages 2-3, part_2 = page 4 to the end
    merger.split(SplitOptions("part_{0}.pdf", [2, 4], SplitMode.INTERVAL))
```

### Page operations

All page numbers are **1-based**. `RangeMode.ODD_PAGES` / `EVEN_PAGES` narrow a start/end range.

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import (
    ExtractOptions, RemoveOptions, SwapOptions, MoveOptions,
    RotateOptions, RotateMode, OrientationOptions, OrientationMode, RangeMode,
)

with Merger("multipage.pdf") as merger:
    merger.extract_pages(ExtractOptions([1, 2, 3]))      # keep only these pages
    merger.save("first_three.pdf")

with Merger("multipage.pdf") as merger:
    merger.remove_pages(RemoveOptions([2]))              # drop page 2
    merger.swap_pages(SwapOptions(1, 3))                 # swap pages 1 and 3
    merger.move_page(MoveOptions(4, 1))                  # move page 4 to position 1
    merger.rotate(RotateOptions(RotateMode.ROTATE90, [1]))
    merger.change_orientation(OrientationOptions(OrientationMode.LANDSCAPE, start_number=1, end_number=2))
    merger.save("reordered.pdf")

# extract a range, even pages only
ExtractOptions(start_number=1, end_number=10, mode=RangeMode.EVEN_PAGES)
```

### Password protection

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import (
    AddPasswordOptions, UpdatePasswordOptions, LoadOptions,
)

# Add a password
with Merger("doc.pdf") as merger:
    merger.add_password(AddPasswordOptions("secret"))
    merger.save("protected.pdf")

# Open a protected file, change or remove its password
with Merger("protected.pdf", LoadOptions(password="secret")) as merger:
    if merger.is_password_set():
        merger.update_password(UpdatePasswordOptions("new-secret"))
    merger.save("rekeyed.pdf")

with Merger("protected.pdf", LoadOptions(password="secret")) as merger:
    merger.remove_password()
    merger.save("unprotected.pdf")
```

### Page builder

`create_page_builder` / `apply_page_builder` assemble a new document from selected pages of multiple loaded documents.

### Page preview

`generate_preview(PreviewOptions(...))` renders pages to images (PNG / JPEG / BMP). Pass a plain Python `create_page_stream(page_number)` callable that returns a writable file or an `io.BytesIO` for each page; the package wraps it as the .NET delegate.

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PreviewOptions, PreviewMode

def create_page_stream(page_number):
    return open("page-%d.png" % page_number, "wb")

with Merger("doc.pdf") as merger:
    merger.generate_preview(PreviewOptions(create_page_stream, PreviewMode.PNG, [1, 2]))
```

Into memory, with a release callback that gets each page as soon as it is written:

```python
import io
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PreviewMode, PreviewOptions

pages = {}  # page number -> PNG bytes

def create_page_stream(page_number):
    return io.BytesIO()

def release_page_stream(page_number, stream):
    pages[page_number] = stream.getvalue()   # the BytesIO create_page_stream returned, now filled

with Merger("doc.pdf") as merger:
    merger.generate_preview(PreviewOptions(create_page_stream, release_page_stream,
                                           PreviewMode.PNG, [1, 2]))
```

`split` takes the same callbacks: pass `create_split_stream(number)` (and optionally `release_split_stream(number, stream)`) instead of a path template:

```python
import io
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import SplitOptions, SplitMode

parts = {}

def create_split_stream(number):
    parts[number] = io.BytesIO()
    return parts[number]

with Merger("doc.pdf") as merger:
    merger.split(SplitOptions(create_split_stream, [1, 2], SplitMode.PAGES))
# parts[1] and parts[2] each hold a one-page PDF
```

> **What a callback can return:** a file opened for writing, an `io.BytesIO`, or a .NET stream. Each page's or part's stream is closed once it is written, so a file is complete on disk and a `BytesIO` holds the bytes; a file the callback opened is closed for you. A `tempfile.SpooledTemporaryFile` is not filled: use a `BytesIO`. The callbacks run on the calling thread. An exception raised in `create_page_stream` or `create_split_stream` stops the call and reaches you; one raised in a release callback does not stop it, and is printed on stderr as `Exception ignored in release callback ...` with its traceback.

### Document info (no full processing)

`get_document_info()` returns an `IDocumentInfo`: `page_count`, `size`, `type` (a `FileType`), and `pages` (a list of `IPageInfo` with `number`, `visible`, `width`, `height`).

```python
from groupdocs.merger import Merger

with Merger("doc.pdf") as merger:
    info = merger.get_document_info()
    print("pages:", info.page_count, "size:", info.size, "type:", info.type.file_format)
    for page in info.pages:
        print("  page %d: %sx%s" % (page.number, page.width, page.height))
```

### Resources a document links to (HTML, MHT, Word, …)

Since engine 26.10 the images, styles and other resources a document links to are **not loaded** by default: a linked image becomes a red-cross placeholder. That keeps an untrusted document from reading local files or calling URLs. For a document you trust:

```python
from groupdocs.merger import Merger
from groupdocs.merger.domain import FileType
from groupdocs.merger.domain.options import LoadOptions

options = LoadOptions(FileType.HTML)
options.skip_external_resources = False   # load the linked resources

with Merger("page.html", options) as merger:
    merger.join("page.html")
    merger.save("pages.html")
```

`options.whitelisted_resources = ["https://cdn.example.com/"]` allows only the listed URL prefixes. Each must be an absolute URI: `Merger(...)` raises `ValueError` for a relative one. To decide per resource, set `options.external_resource_handler` to a function `on_loading(args)` or an object with an `on_loading(args)` method: `args.uri` is the reference, `args.skipped = True` skips it, and `args.data = <bytes>` supplies the bytes to use. The handler has the last word: it can skip what `skip_external_resources = False` or the whitelist allows. An exception the handler raises reaches the caller.

A relative link (`<img src="photo.png">`) is resolved against the **working directory**, not the document's folder: from another directory it stays a placeholder even with `skip_external_resources = False`. Run from the document's folder, or read the file in the handler and supply it in `args.data`. Resources are fetched when the engine first reads the document (`get_document_info`, `join`, a preview), not by the constructor.

## Command line (`groupdocs-merger`)

The package installs a console command for joining and splitting without writing code:

```bash
groupdocs-merger merge report.pdf appendix.pdf -o combined.pdf
groupdocs-merger merge sales-1.xlsx sales-2.xlsx -o sales.xlsx --sheet-mode rows --skip-rows 1
groupdocs-merger merge scan-1.png scan-2.png -o scans.png --image-layout horizontal
groupdocs-merger split handbook.pdf -o parts --at 3,6          # pages 1-2, 3-5, 6 to the end
groupdocs-merger split handbook.pdf -o pages --pages 1- --name page-{0}.pdf
groupdocs-merger extract contract.pdf -o pages.pdf --pages 2-4,7
groupdocs-merger remove scan.pdf -o odd.pdf --pages 1- --even
python -m groupdocs.merger --version
```

| Command | Writes | Options |
|---|---|---|
| `merge INPUT INPUT... -o OUTPUT` | The documents joined in order, in the first document's format | `--image-layout vertical\|horizontal`, `--word-mode default\|continuous\|disable-section-breaks`, `--sheet-mode worksheets\|rows`, `--skip-rows N`, `--password` |
| `split INPUT -o FOLDER` | One file per page of `--pages LIST`, or a new file at each page of `--at LIST`; a text file splits by lines | `--name PATTERN` (`{0}`: the page number with `--pages`, the part's index from 0 with `--at` and for a text file), `--odd`, `--even`, `--password` |
| `extract INPUT -o OUTPUT --pages LIST` | Only the listed pages | `--odd`, `--even`, `--password` |
| `remove INPUT -o OUTPUT --pages LIST` | The document without the listed pages | `--odd`, `--even`, `--password` |

What to know when you suggest it:
- Pages count from 1: `1,3,5-7` lists pages, and `5-` runs to the last page.
- `--license SOURCE` applies a licence file or URL first; `GROUPDOCS_LIC_PATH` also works. Without a licence the command runs in evaluation mode (see Licensing).
- A mistake in the command line exits with code 2 and writes nothing; a document the engine cannot process exits with code 1, with the engine's message.
- It has no preview, password or page-reordering commands: use the Python API for those.

## Licensing

```python
from groupdocs.merger import License

# From file
License().set_license("path/to/license.lic")

# From stream
with open("license.lic", "rb") as f:
    License().set_license(f)
```

Or auto-apply: `export GROUPDOCS_LIC_PATH="path/to/license.lic"` (a file or a URL), applied at the first Merger call. If that licence cannot be applied (expired, for another product, missing), every Merger call raises `LicenseError` with the reason until a licence is applied; `GROUPDOCS_LIC_STRICT=0` runs in evaluation mode with a `LicenseWarning` instead. Both are importable from `groupdocs.merger`.

Metered licensing is also available:

```python
import os
from groupdocs.merger import Metered

public_key = os.environ.get("GROUPDOCS_METERED_PUBLIC_KEY")
private_key = os.environ.get("GROUPDOCS_METERED_PRIVATE_KEY")
if public_key and private_key:
    metered = Metered()
    metered.set_metered_key(public_key, private_key)
    print(metered.get_consumption_quantity(), metered.get_consumption_credit())
```

**Evaluation vs licensed.** Without a licence the library still runs, with two limits:
- only the first three pages of a document are processed: a result holds at most three pages, a split writes at most three parts, previews stop at page 3, and `get_document_info` reports at most three pages;
- results carry the notice "Created with evaluation version of GroupDocs.Merger": on every page of a PDF and every slide of a presentation, at the start of a Word document, and on an extra "Evaluation Warning" worksheet in a spreadsheet.

Set `GROUPDOCS_LIC_PATH` (or call `License().set_license(...)`) to lift both. A 30-day full licence is free: https://purchase.groupdocs.com/temporary-license

## API Reference

### Merger

| Method | Returns | Description |
|---|---|---|
| `Merger(file_path / stream [, load_options [, settings]])` | | Open by path or binary stream; optional `LoadOptions` and `MergerSettings`. Use as a context manager. |
| `join(file_path / stream [, join_options])` | `IMerger` | Append another document; optional `JoinOptions` / `PageJoinOptions` / `ImageJoinOptions` / `WordJoinOptions` / `PdfJoinOptions` / `SpreadsheetJoinOptions`. |
| `split(split_options)` | `IMerger` | Split into several files via `SplitOptions` or `TextSplitOptions`: a path template with `{0}`, or a `create_split_stream(number)` callback. |
| `extract_pages(extract_options)` | `IMerger` | Keep only the pages named by `ExtractOptions`. |
| `remove_pages(remove_options)` | `IMerger` | Delete the pages named by `RemoveOptions`. |
| `swap_pages(swap_options)` | `IMerger` | Swap two pages (`SwapOptions(first, second)`). |
| `move_page(move_options)` | `IMerger` | Move a page to a new position (`MoveOptions(from, to)`). |
| `rotate(rotate_options)` | `IMerger` | Rotate pages (`RotateOptions(RotateMode.ROTATE90, [pages])`). |
| `change_orientation(orientation_options)` | `IMerger` | Set portrait/landscape (`OrientationOptions`). |
| `add_password(add_password_options)` | `IMerger` | Protect output with a password. |
| `is_password_set()` | `bool` | Whether the loaded document is protected. |
| `remove_password()` | `IMerger` | Strip protection. |
| `update_password(update_password_options)` | `IMerger` | Change the password. |
| `import_document(import_document_options)` | `IMerger` | Embed an OLE object / attachment (`Ole*Options`, `PdfAttachmentOptions`). |
| `create_page_builder([page_builder_options])` | `PageBuilder` | Start assembling a document from selected pages. |
| `apply_page_builder(page_builder)` | `None` | Apply a built page selection. |
| `generate_preview(preview_options)` | `None` | Render pages to images via a `create_page_stream(page_number)` callable (`PreviewMode.PNG`/`JPEG`/`BMP`) that returns a file or a `BytesIO`. |
| `get_document_info()` | `IDocumentInfo` | `page_count`, `size`, `type`, `pages` (list of `IPageInfo`). |
| `save(file_path / stream [, save_options])` | `IMerger` | Write current state; optional `SaveOptions` / `PdfSaveOptions`. |
| `dispose()` | `None` | Release the document (handled by `with`). |

### Options & enums

| Type | Notes |
|---|---|
| `JoinOptions(file_type)` / `PageJoinOptions(page_numbers, …)` | Whole-document or page-subset join. |
| `ImageJoinOptions(file_type, image_join_mode)` | `ImageJoinMode.HORIZONTAL` / `VERTICAL`. Required to join images. |
| `WordJoinOptions` / `PdfJoinOptions` | `WordJoinMode`, `WordJoinCompliance`; `use_bookmarks`, `preserve_accessibility`. |
| `SpreadsheetJoinOptions()` | `mode` (`SpreadsheetJoinMode.WORKSHEETS` / `ROWS`), `skip_rows`, `sheet_matching` (`SpreadsheetSheetMatching.BY_INDEX` / `FIRST_SHEET_ONLY`). |
| `SplitOptions(file_path_format or create_split_stream, page_numbers[, split_mode])` | `SplitMode.PAGES` / `INTERVAL`. |
| `TextSplitOptions(file_path_format or create_split_stream[, mode], line_numbers)` | `TextSplitMode.LINES` / `INTERVAL`. |
| `ExtractOptions` / `RemoveOptions` / `RotateOptions` / `OrientationOptions` | Accept `page_numbers=[…]` or `start_number`/`end_number` + `RangeMode`. |
| `SwapOptions(first_page_number, second_page_number)` | 1-based page numbers. |
| `MoveOptions(page_number_to_move, new_page_number)` | 1-based page numbers. |
| `RotateMode` | `ROTATE90`, `ROTATE180`, `ROTATE270`. |
| `OrientationMode` | `PORTRAIT`, `LANDSCAPE`. |
| `RangeMode` | `ALL_PAGES`, `ODD_PAGES`, `EVEN_PAGES`. |
| `AddPasswordOptions(password)` / `UpdatePasswordOptions(new_password)` | Document password management. |
| `PdfSecurityOptions(password)` | `owner_password`, `permissions` (`PdfSecurityPermissions`). |
| `LoadOptions(password)` / `LoadOptions(file_type[, password[, encoding]])` | Open a protected or extension-less input. No constructor without arguments. `skip_external_resources` (default `True`), `whitelisted_resources`, `external_resource_handler`. |
| `SaveOptions` / `PdfSaveOptions` | `PdfSaveOptions.accesibility_settings` for tagged PDF. |
| `PreviewOptions(create_page_stream[, release_page_stream], preview_mode[, page_numbers])` | `PreviewMode.PNG` / `JPEG` / `BMP`. |

### License / Metered

`License().set_license(path_or_stream)` · `Metered().set_metered_key(public, private)` · `Metered().get_consumption_quantity()` · `Metered().get_consumption_credit()`

## Key Patterns

- **Properties**: use `snake_case` -- auto-mapped to .NET `PascalCase`. A misspelled property raises `AttributeError` with a "Did you mean" hint (since 26.12; before, `options.use_bookmark = True` was stored on the Python object and did nothing)
- **Context managers**: `with Merger(...) as m:` releases the document
- **Chaining**: operations change the document in place; run several before one `save()`
- **1-based pages**: every page number argument starts at 1, not 0
- **Paths**: relative output paths and split templates (`"page_{0}.pdf"`) are relative to the working directory
- **Streams**: pass `open("file", "rb")` or `io.BytesIO(data)` where .NET expects a Stream. A file object stays open and is read from its current position. A `BytesIO` passed to `save()` holds the result afterwards; one returned from a preview or split callback holds its page or part
- **Enums**: case-insensitive, lazy-loaded (e.g., `FileType.PDF`, `RotateMode.ROTATE90`)
- **Collections**: `for page in info.pages` and `len(...)` work on .NET collections
- **Exceptions**: catch `PasswordRequiredException` / `IncorrectPasswordException` / `FileCorruptedException` / `FileTypeNotSupportedException` / `MissingDependencyException` (all subclass `GroupDocsMergerException`)

## Multiprocessing and web servers

The engine runs in your Python process on an embedded .NET runtime, and .NET does not survive `fork()`. Once a process has made its first GroupDocs call, a process forked from it cannot use GroupDocs.

**Safe:**
- threads, with one `Merger` per thread;
- `uvicorn --workers N`, and `gunicorn` without `--preload`: each worker imports the app itself;
- `multiprocessing.get_context("spawn")` or `"forkserver"` (the Linux default from Python 3.14), e.g. `ProcessPoolExecutor(mp_context=multiprocessing.get_context("spawn"))`;
- forking before the first GroupDocs call.

**Not safe**, once the parent has made a GroupDocs call:
- the `fork` start method (the Linux default before Python 3.14);
- `gunicorn --preload` with an app that calls GroupDocs while loading;
- Celery's prefork pool.

Such a child gets `RuntimeError: The .NET runtime cannot be used in a process forked after it started ...` at its first GroupDocs call, and the parent keeps working. Wheels up to 26.6.0 instead crashed the **parent** with a segmentation fault.

## Platform Requirements

| Platform | Requirements |
|---|---|
| Windows | None |
| Linux (glibc 2.27+: Ubuntu 18.04+, Debian 10+, RHEL 8+) | `apt install libicu-dev libfontconfig1`; `libgdiplus` only for OneNote documents; the Microsoft core fonts (`ttf-mscorefonts-installer`, Debian: enable `contrib`) only to paginate an EPUB as on Windows |
| macOS 12+ (Intel, Apple Silicon) | None; `brew install mono-libgdiplus` only for OneNote documents |

The wheel tags state these floors (`manylinux_2_27_x86_64`, `macosx_12_0_x86_64`, `macosx_12_0_arm64`), so pip 20.3+ refuses an older OS up front instead of installing a runtime that cannot start. There is no 32-bit Windows wheel.

**Format support by platform:**

| Format family | Windows | Linux / macOS |
|---|:---:|:---:|
| OneNote (ONE) | Yes | With `libgdiplus` installed |
| Presentations (PPTX, PPT, PPS, POT*, ODP, OTP) | Yes | Yes; on Linux with fontconfig (`libfontconfig1`) |
| All other formats | Yes | Yes |

Windows wheels run the Windows build of the engine (`GroupDocs.Merger.Net100.Windows`), and Linux/macOS wheels its cross-platform build (`GroupDocs.Merger.Net100`), which needs `libgdiplus` only to open OneNote documents.

## Troubleshooting

**`PasswordRequiredException` / `IncorrectPasswordException`** -- the source is encrypted. Open it with `Merger(path, LoadOptions(password="..."))`.

**`MissingDependencyException` ("A required component is not available ...") opening a OneNote document** (Linux/macOS) -- install libgdiplus: `sudo apt install libgdiplus` / `brew install mono-libgdiplus`. No other format needs it.

**The same `MissingDependencyException` opening a presentation, naming `libaspose.slides.drawing.capi`** (Linux) -- fontconfig is missing: `sudo apt install libfontconfig1`.

**`FileCorruptedException` opening an EPUB, or `Value cannot be null. (Parameter 'trueTypeFont')` previewing a Visio diagram** (Linux) -- no font is installed: `sudo apt install libfontconfig1` brings DejaVu.

**"Requested join operation is not supported for the '.png' image type with undefined ImageJoinOptions"** -- images join only with `ImageJoinOptions`: `merger.join("b.png", ImageJoinOptions(FileType.PNG, ImageJoinMode.VERTICAL))`.

**`FileTypeNotSupportedException` or "is not supported" when joining** -- the two documents' formats cannot be joined. Join documents of the same family, or join into a PDF, XPS, DOC or DOCX document where the formats table allows it.

**`TypeError: __init__() - no overload matched call` from `LoadOptions()`** -- `LoadOptions` has no constructor without arguments: `LoadOptions("password")`, `LoadOptions(FileType.HTML)`.

**"Line number should be equal or less than lines count 1" splitting a text file** (Windows) -- a known issue of engine 26.11: on Windows only CRLF line breaks are counted. Convert the file's LF breaks to CRLF first.

**Text parts start with a byte order mark and use CRLF line breaks** -- a known issue of engine 26.11, on every platform: read parts with `encoding="utf-8-sig"`.

**A red cross where an HTML or MHT document showed an image** -- linked resources are not loaded by default since engine 26.10. See [Resources a document links to](#resources-a-document-links-to-html-mht-word-).

**`AttributeError: ... Did you mean ...?`** -- the property name is misspelled; use the suggested one.

**`LicenseError`** -- the licence in `GROUPDOCS_LIC_PATH` (or `License().set_license`) cannot be applied; the message says why. Fix or remove the variable, or set `GROUPDOCS_LIC_STRICT=0` to run in evaluation mode.

**Garbled text / missing fonts, or an EPUB with more pages than on Windows** (Linux) -- install the fonts the documents use; the Microsoft core fonts give Windows' layout: `sudo apt install ttf-mscorefonts-installer && sudo fc-cache -f`

**`DllNotFoundException: libSkiaSharp`** -- stale system copy conflicts with bundled version. Rename it: `sudo mv /usr/local/lib/libSkiaSharp.dylib /usr/local/lib/libSkiaSharp.dylib.bak`

**An `Aspose/Drawing/SystemFontCache.xml` appears in the working directory** (Linux) -- the engine's font cache goes there only when `~/.local/share` cannot be created, as in a read-only home; the package creates the folder otherwise (wheels up to 26.6.0 did not). Set `XDG_DATA_HOME` to a writable folder.

**The process exits with code 134 and `Couldn't find a valid ICU package`**, with no Python exception (Linux) -- ICU is missing. Install it: `sudo apt install libicu-dev`. Do NOT set `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT` instead.

**`RuntimeError: The .NET runtime cannot be used in a process forked after it started`**, or the parent process dying with a segmentation fault (up to 26.6.0) -- a worker was forked after the parent's first GroupDocs call. See [Multiprocessing and web servers](#multiprocessing-and-web-servers).

**`is not a supported wheel on this platform` / `No matching distribution found for groupdocs-merger-net` / pip installs a version older than 26.12** -- the OS is older than glibc 2.27 / macOS 12, or pip is older than 20.3 (`python -m pip install --upgrade pip`). Versions up to 26.6 were tagged for older systems, so an unpinned install falls back to them, and they fail at first use there. On an Intel Mac, a Python built against an old SDK reports macOS 10.16: use pip 24.1+ or `SYSTEM_VERSION_COMPAT=0 pip install groupdocs-merger-net`.

**`TypeLoadException`** -- reinstall: `pip install --force-reinstall groupdocs-merger-net`

**Still stuck?** Post your question at https://forum.groupdocs.com/c/merger/ -- the development team responds directly.
````

## See also

- [Quick Start Guide]({{< ref "merger/python-net/getting-started/quick-start-guide" >}}) — your first merge in five minutes
- [Developer Guide]({{< ref "merger/python-net/developer-guide" >}}) — runnable examples for every API surface
- [API Reference](https://reference.groupdocs.com/merger/python-net/) — full class and method documentation
