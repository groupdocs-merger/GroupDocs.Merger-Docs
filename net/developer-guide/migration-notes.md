---
id: migration-notes
url: merger/net/migration-notes
title: Migration Notes
weight: 100
description: "How to migrate from earlier versions of GroupDocs.Merger for .NET"
keywords: 
productName: GroupDocs.Merger for .NET
hideChildren: False
---
### Why To Migrate?
 
Here are the key reasons to use the new updated API provided by GroupDocs.Merger for .NET since version 19.9:
*   **[Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger)** class introduced as a **single entry point** to manage the document processing of any supported file format (instead of **DocumentHander** class from previous versions).     
*   Product architecture was redesigned from scratch in order to **decreased memory usage** (from 10% to 400% approx. depending on document type).    
*   Document processing **API simplified and improved** so it’s easy to instantiate proper options class and control over document structure manipulation processes.
    

### How To Migrate?

Here is a brief comparison of how to join documents using old and new API.  

**Old coding style**

```csharp
string sourceFile1 = CommonUtilities.fileOne + fileOne;
string sourceFile2 = CommonUtilities.fileTwo + fileTwo;


// Preparing.
string password = "SomePasswordString";
Stream openFile1 = new FileStream(sourceFile1, FileMode.Open);
Stream openFile2 = new FileStream(sourceFile2, FileMode.Open);

List<JoinItem> documentStreams = new List<JoinItem>();

JoinItem item1 = new JoinItem(openFile1, FileFormat.Docx, password);
documentStreams.Add(item1);
JoinItem item2 = new JoinItem(openFile2, FileFormat.Docx, password);
documentStreams.Add(item2);


// Main method.
DocumentResult result = new DocumentHandler().Join(documentStreams);

Stream documentStream = result.Stream;
var fileStream = File.Create(CommonUtilities.outputPath + "OutPut." + FileFormat.Docx);
documentStream.CopyTo(fileStream);
documentStream.Close();
```

**New coding style**

{{< tabs "migrate-join-documents" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
// ...

using (Merger merger = new Merger("sample1.docx"))
{
    merger.Join("sample2.docx");
    merger.Save("./result.docx");
}
```
{{< /tab >}}
{{< tab "sample1.docx" >}}
{{< tab-text >}}
`sample1.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/migration-notes/sample1.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.docx" >}}
{{< tab-text >}}
`sample2.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/migration-notes/sample2.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "result.docx" >}}  
```text
Binary file (DOCX, 12 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/migration-notes/MigrateJoinDocuments/result.docx)
{{< /tab >}}
{{< /tabs >}}

For more code examples and specific use cases please refer to our [Developer Guide]({{< ref "merger/net/developer-guide/_index.md" >}}) documentation or [GitHub](https://github.com/groupdocs-merger/GroupDocs.Merger-for-.NET) samples and showcases.
