---
id: hello-world
url: merger/python-net/hello-world
title: Hello, World!
second_title: Basic Example of Using GroupDocs.Merger for Python via .NET
linkTitle: Hello World
weight: 2
keywords: "hello world, example, get started, merge PDF, join documents, GroupDocs.Merger, python"
description: Quickly get started with GroupDocs.Merger for Python via .NET by merging two PDF documents in a simple example.
productName: GroupDocs.Merger for Python via .NET
hideChildren: False
toc: True
---

## Introduction
A "Hello, World!" example is often the first step when exploring GroupDocs.Merger for Python via .NET. It serves as a simple test to confirm that your development environment is correctly set up and that the library is functioning as expected.

## Overview
GroupDocs.Merger for Python via .NET joins documents into one, splits them, and extracts, removes, moves and rotates their pages. A wide range of [supported formats]({{< ref "merger/python-net/getting-started/supported-document-formats.md" >}}) makes it versatile for different use cases.

## How to merge two documents
The following steps demonstrate how to merge two PDF documents using GroupDocs.Merger for Python via .NET:

1. Import the `Merger` class from `groupdocs.merger`.
2. Open a `Merger` with the path to the first document.
3. Append the second document with `join()`.
4. Save the result with `save()`.

## Complete example
The example below appends one PDF document to another and saves both as a single PDF:

{{< tabs "hello-world" >}}
{{< tab "hello_world.py" >}}
```python
from groupdocs.merger import Merger

def hello_world():
    # Open the first document, append the second one, and save the result
    with Merger("./input.pdf") as merger:
        merger.join("./input2.pdf")
        merger.save("./output.pdf")

    print("Documents merged successfully. Output saved to ./output.pdf.")

if __name__ == "__main__":
    hello_world()
```
{{< /tab >}}
{{< tab "input.pdf" >}}
{{< tab-text >}}
`input.pdf` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/getting-started/hello-world/input.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "input2.pdf" >}}
{{< tab-text >}}
`input2.pdf` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/getting-started/hello-world/input2.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.pdf" >}}  
```text
Binary file (PDF, 602 KB)
```
[Download full output](/merger/python-net/_output_files/getting-started/hello-world/hello_world/output.pdf)
{{< /tab >}}
{{< /tabs >}}

The result keeps the format of the first document: `output.pdf` holds the three pages of `input.pdf` followed by the two pages of `input2.pdf`. Without a license, GroupDocs.Merger runs in evaluation mode, so the result holds the first three pages only and carries an evaluation notice: see [Licensing and Evaluation]({{< ref "merger/python-net/getting-started/licensing-and-subscription.md" >}}).

The same three calls merge Word documents, spreadsheets, presentations, images and other formats: [Merge files]({{< ref "merger/python-net/developer-guide/merge/_index.md" >}}) has an example for each, with the options each format takes.

## Additional resources
This demo references the GroupDocs.Merger for Python via .NET [code samples](https://github.com/groupdocs-merger/GroupDocs.Merger-for-Python-via-.NET/).
