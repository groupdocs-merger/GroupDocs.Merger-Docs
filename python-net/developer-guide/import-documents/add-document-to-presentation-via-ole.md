---
id: add-document-to-presentation-via-ole
url: merger/python-net/add-document-to-presentation-via-ole
title: Add document to Presentation via OLE
weight: 3
description: "This article explains how to embed a document into a presentation as an OLE object with GroupDocs.Merger for Python via .NET."
keywords: Presentation via OLE, Object Linking and Embedding, embed PDF into PowerPoint, OlePresentationOptions
productName: GroupDocs.Merger for Python via .NET
hideChildren: False
toc: True
---
## What is an OLE object?

OLE stands for "Object Linking and Embedding", a Microsoft technology that lets one document carry content produced by another application. For example, an Excel spreadsheet or a PowerPoint presentation can be embedded into a document edited in a word processor. All the related data then stays in one document, which is easy to share.

## How to add an OLE object to a presentation

GroupDocs.Merger for Python via .NET embeds a document into a slide of a presentation in three steps:

1. Create an [`OlePresentationOptions`](https://reference.groupdocs.com/merger/python-net/groupdocs.merger.domain.options/olepresentationoptions/) with the path to the file to embed and the number of the slide to put it on.
2. Create a `Merger` with the path to the presentation, and call `merger.import_document()` with the options.
3. Call `merger.save()` with the path of the result.

The following example embeds a PDF file into a PowerPoint presentation:

{{< tabs "add-document-to-presentation-via-ole" >}}
{{< tab "add_document_to_presentation_via_ole.py" >}}
```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import OlePresentationOptions

def add_document_to_presentation_via_ole():
    # Embed the PDF file on slide 2, near the slide's top left corner
    page_number = 2
    ole_options = OlePresentationOptions("./embedded.pdf", page_number)
    ole_options.x = 10
    ole_options.y = 10

    with Merger("./input.ppt") as merger:
        merger.import_document(ole_options)
        merger.save("./output.ppt")

if __name__ == "__main__":
    add_document_to_presentation_via_ole()
```
{{< /tab >}}
{{< tab "input.ppt" >}}
{{< tab-text >}}
`input.ppt` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/developer-guide/import-documents/add-document-to-presentation-via-ole/input.ppt) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "embedded.pdf" >}}
{{< tab-text >}}
`embedded.pdf` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/developer-guide/import-documents/add-document-to-presentation-via-ole/embedded.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}

### Explanation

- **`OlePresentationOptions("./embedded.pdf", page_number)`**: the file to embed and the slide to put it on, counting from 1.
- **`x` and `y`**: the position of the object's frame on the slide; `width` and `height` set its size.

## API reference

- [`Merger`](https://reference.groupdocs.com/merger/python-net/groupdocs.merger/merger/) — `import_document`, `save`.
- [`OlePresentationOptions`](https://reference.groupdocs.com/merger/python-net/groupdocs.merger.domain.options/olepresentationoptions/) — the file to embed, its slide, position and size.

## See also

- [Import documents]({{< ref "merger/python-net/developer-guide/import-documents/_index.md" >}})
- [Merge PowerPoint presentations]({{< ref "merger/python-net/developer-guide/merge/powerpoint.md" >}})
