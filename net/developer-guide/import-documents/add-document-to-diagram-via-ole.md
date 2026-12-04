---
id: add-document-to-diagram-via-ole
url: merger/net/add-document-to-diagram-via-ole
title: Add document to Diagram via OLE
weight: 5
description: "This article explains how to add document to Diagram via OLE with GroupDocs.Merger within your .NET applications."
keywords: add document to Diagram via OLE
productName: GroupDocs.Merger for .NET
hideChildren: False
---
## What is OLE object for Diagram?

The OLE technology provided by Microsoft allows to insert some other document content into the shape with size and coordinates which are previosly selected by X, Y, Width and Height of the currently editing Diagram page. For example, the Slides document can be inserted in the Diagram document inside of shape as was presented in the example below.

## Add document to Diagram via OLE

**[GroupDocs.Merger](https://products.groupdocs.com/merger/net)** provides an ability to add other single document as embedded document to Presentation.   
Here are the steps for it:

*   Initialise [OleDiagramOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/olediagramoptions) class with embedded file path and page number;
*   Instantiate [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) object with source document path or stream;
*   Call [ImportDocument](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/importdocument) method and pass [OleDiagramOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/olediagramoptions) object to it;
*   Call [Save](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/save/#save_1) method and pass desired file path to save resultant document.

The following code sample demonstrates how to add other single document as embedded document to Diagram page:

{{< tabs "add-document-to-diagram-via-ole" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

string filePath = "sample.vsdx";
string filePathEmbedded = "embedded.pptx";
string filePathOut = "./result.vsdx";

int pageNumber = 2;
OleDiagramOptions oleDiagramOptions = new OleDiagramOptions(filePathEmbedded, pageNumber);
oleDiagramOptions.X = 1;
oleDiagramOptions.Y = 1;
oleDiagramOptions.Width = 2;
oleDiagramOptions.Height = 1;

using (Merger merger = new Merger(filePath))
{
    merger.ImportDocument(oleDiagramOptions);
    merger.Save(filePathOut);
}
```
{{< /tab >}}
{{< tab "sample.vsdx" >}}
{{< tab-text >}}
`sample.vsdx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/import-documents/add-document-to-diagram-via-ole/sample.vsdx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "embedded.pptx" >}}
{{< tab-text >}}
`embedded.pptx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/import-documents/add-document-to-diagram-via-ole/embedded.pptx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.vsdx" >}}  
```text
Binary file (VSDX, 464 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/import-documents/add-document-to-diagram-via-ole/AddDocumentToDiagramViaOle/result.vsdx)
{{< /tab >}}
{{< /tabs >}}
