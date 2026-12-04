# GroupDocs.Merger Docs - AGENTS.md

> Instructions for AI agents working with **GroupDocs.Merger** documentation in this repository.

GroupDocs.Merger is an on-premise SDK that joins documents into one, splits them, and extracts, removes, moves, swaps and rotates their pages, in Word, Excel, PowerPoint, PDF, Visio, OneNote, OpenDocument, eBook, web, image, text, archive and audio formats. It also adds, changes and removes document passwords, embeds documents as OLE objects or PDF attachments, and renders page previews.

**Supported formats (canon):** the per-platform tables below. Format lists differ between platforms, so do not quote one platform's list or count for another.

## Platforms in this docs tree

| Platform slug | Docs hub | Formats table |
|---|---|---|
| `net` | [net/_index.md](net/_index.md) | [net/getting-started/supported-document-formats.md](net/getting-started/supported-document-formats.md) |
| `java` | [java/_index.md](java/_index.md) | [java/getting-started/supported-document-formats.md](java/getting-started/supported-document-formats.md) |
| `nodejs-java` | [nodejs-java/_index.md](nodejs-java/_index.md) | [nodejs-java/getting-started/supported-document-formats.md](nodejs-java/getting-started/supported-document-formats.md) |
| `python-net` | [python-net/_index.md](python-net/_index.md) | [python-net/getting-started/supported-document-formats.md](python-net/getting-started/supported-document-formats.md) |
| `mcp` | [mcp/_index.md](mcp/_index.md) | [mcp/supported-formats.md](mcp/supported-formats.md) |

## .NET target frameworks (canon)

When documenting .NET install/runtime requirements, quote [net/getting-started/system-requirements.md](net/getting-started/system-requirements.md) and do not invent other TFMs. The GroupDocs.Merger 26.11 NuGet package is a metapackage that covers `net462`, `net48`, `net6.0`, `net6.0-windows`, `net8.0`, `net8.0-windows`, `net10.0` and `net10.0-windows` (runtime packages `GroupDocs.Merger.Net462`, `.Net48`, `.Net60`, `.Net60.Windows`, `.Net80`, `.Net80.Windows`, `.Net100`, `.Net100.Windows`). NuGet picks the runtime package from the application's target framework: `net47x` resolves to the `net462` build, `net481` to the `net48` build, `net7.0` to the `net6.0` builds, `net9.0` to the `net8.0` builds, and later TFMs to the `net10.0` builds. On Linux and macOS the cross-platform builds need extra components for OneNote and SVG documents, as the system requirements page describes.

The Python package (`groupdocs-merger-net`) embeds its own .NET runtime, so Python readers install no .NET at all. Its requirements are on [python-net/getting-started/system-requirements.md](python-net/getting-started/system-requirements.md).

## Product lines (do not confuse)

| Line | Where to send readers |
|---|---|
| **On-premise SDK** (this docs tree) | Platform hubs above; examples repos; NuGet / Maven / PyPI / npm packages |
| **GroupDocs.Merger MCP server** (this docs tree, `mcp/`) | An MCP server that merges documents and extracts pages for AI agents, locally |
| **GroupDocs Cloud** | Separate Cloud product docs/packages - do not mix install snippets |

## Editing conventions

- The public URL of a page comes from its `url:` front matter, not from its file path. Keep `url:` unchanged when you move or rename a file.
- `{{< ref "..." >}}` resolves content paths: after moving a file, update every `ref` that points to it.
- Redirects are Hugo `aliases:` front matter on the destination page.
- Menu titles (`title:`, `linkTitle:`) are plain text: no emoji.
- Code examples on a page have runnable counterparts in the platform's examples repository; keep the two in sync.
- net and python-net: three folders are generated, so do not edit them by hand:
  - `_sample_files/` comes from GroupDocs.Merger-SampleFiles (`tools/sync.ps1`);
  - `_output_files/` comes from docs-to-code-examples (`generate_outputs.py` of `net-docs-to-code-examples` or `python-net-docs-to-code-examples`);
  - `_preview/` (page images of both) comes from the site repo's `scripts/doc-preview` (`render --html --zips`). Re-render it whenever a sample or an output changes.
  A code example's input tab links its sample and its output tab previews its result, so a page needs no screenshot of that result. `.gitattributes` keeps these folders byte for byte (`-text`): do not normalise their line endings.
- net: each C# example group has a unique, descriptive tab id (`{{< tabs "merge-pdf-files" >}}`). The id names the generated class and the output files, so keep ids unique across the platform and don't reuse `example1`.
- net: an example opens its inputs by the bare file names its input tabs show (`new Merger("sample1.pdf")`) and saves to `./name` (`merger.Save("./result.pdf")`). `Save("result.pdf")` writes into an `Output` folder under the application's base directory, not into the current directory, where the reader and the examples runner look.
- net: the use-case pages that quote a companion repository (for example [build-word-document-from-selected-pages](net/getting-started/use-cases/build-word-document-from-selected-pages.md)) keep plain code blocks without tabs: their code is that repository's, which has its own inputs.

## Useful entry URLs

| Resource | URL |
|---|---|
| Docs home | [https://docs.groupdocs.com/merger/](https://docs.groupdocs.com/merger/) |
| Products | [https://products.groupdocs.com/merger/](https://products.groupdocs.com/merger/) |
| Releases | [https://releases.groupdocs.com/merger/](https://releases.groupdocs.com/merger/) |
| API reference | [https://reference.groupdocs.com/merger/](https://reference.groupdocs.com/merger/) |
| Examples (.NET) | [https://github.com/groupdocs-merger/GroupDocs.Merger-for-.NET](https://github.com/groupdocs-merger/GroupDocs.Merger-for-.NET) |
| Examples (Java) | [https://github.com/groupdocs-merger/GroupDocs.Merger-for-Java](https://github.com/groupdocs-merger/GroupDocs.Merger-for-Java) |
| Examples (Node.js) | [https://github.com/groupdocs-merger/GroupDocs.Merger-for-Node.js-via-Java](https://github.com/groupdocs-merger/GroupDocs.Merger-for-Node.js-via-Java) |
| Examples (Python) | [https://github.com/groupdocs-merger/GroupDocs.Merger-for-Python-via-.NET](https://github.com/groupdocs-merger/GroupDocs.Merger-for-Python-via-.NET) |
| MCP server | [https://github.com/groupdocs-merger/GroupDocs.Merger.Mcp](https://github.com/groupdocs-merger/GroupDocs.Merger.Mcp) |
