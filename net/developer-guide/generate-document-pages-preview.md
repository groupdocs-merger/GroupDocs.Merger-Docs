---
id: generate-document-pages-preview
url: merger/net/generate-document-pages-preview
title: Generate document pages preview
weight: 7
description: "Following this guide you will learn how to generate PDF, Word (DOC, DOCX), Excel(XLS, XLSX), PowerPoint(PPT, PPTX) documents thumbnails and preview document pages using GroupDocs.Merger for .NET API."
keywords: Preview document pages, Document pages as PNG, document pages as JPG, Document preview
productName: GroupDocs.Merger for .NET
hideChildren: False
---
**[GroupDocs.Merger](https://products.groupdocs.com/merger/net)** provides [PreviewOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/previewoptions) class to specify different options to manage preview of document pages.  
  
Here are the steps to generate document preview with GroupDocs.Merger:
*   Create new instance of [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class and pass source document path as a constructor parameter.    
*   Instantiate the [PreviewOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/previewoptions) object with:    
    *   delegate for each page stream creation (see event handler [CreatePageStream](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.common/createpagestream));         
    *   image preview format - PNG / JPG / BMP;        
    *   page numbers to process;        
    *   custom size of preview images (if needed).           
{{< alert style="info" >}} 
Stream that were created by [CreatePageStream](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.common/createpagestream) delegate will be disposed automatically once after generation of preview image. If you need to implement custom image preview stream disposing you have to pass additional argument [ReleasePageStream](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.common/releasepagestream) to clean up resources.  
{{< /alert >}}     
*   Call [GeneratePreview](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger/generatepreview) method of [Merger](https://reference.groupdocs.com/merger/net/groupdocs.merger/merger) class instance and pass [PreviewOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/previewoptions) to it.
    

## CreatePageStream delegate implementation

GroupDocs.Merger expects [CreatePageStream](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.common/createpagestream) delegate to obtain each page stream for image preview generation process

```csharp
static Stream CreatePageStream(int pageNumber)
{
    // One JPEG file for each page, in the GeneratePreviewFolder folder
    Directory.CreateDirectory("GeneratePreviewFolder");
    return File.Create(Path.Combine("GeneratePreviewFolder", "image-" + pageNumber + ".jpg"));
}
```

## ReleasePageStream delegate implementation

```csharp
static void ReleasePageStream(int pageNumber, Stream pageStream)
{
    // The image is complete once its stream is closed
    pageStream.Dispose();
    Console.WriteLine("Image file {0} is ready for preview", Path.Combine("GeneratePreviewFolder", "image-" + pageNumber + ".jpg"));
}
```

## Generate document preview from file on local disk

{{< tabs "generate-preview-images" >}}
{{< tab "C#" >}}
```csharp
using System.IO;
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

using (Merger merger = new Merger("sample.xlsx"))
{
    IPreviewOptions previewOption = new PreviewOptions(CreatePageStream, PreviewMode.JPEG);
    merger.GeneratePreview(previewOption);
}

static Stream CreatePageStream(int pageNumber)
{
    // One JPEG file for each page, in the GeneratePreviewFolder folder
    Directory.CreateDirectory("GeneratePreviewFolder");
    return File.Create(Path.Combine("GeneratePreviewFolder", "image-" + pageNumber + ".jpg"));
}
```
{{< /tab >}}
{{< tab "sample.xlsx" >}}
{{< tab-text >}}
`sample.xlsx` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/generate-document-pages-preview/sample.xlsx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "generate-preview-images.zip" >}}  
```text
GeneratePreviewFolder/image-1.jpg (565 KB)
GeneratePreviewFolder/image-2.jpg (567 KB)
GeneratePreviewFolder/image-3.jpg (570 KB)
GeneratePreviewFolder/image-4.jpg (577 KB)
GeneratePreviewFolder/image-5.jpg (577 KB)
GeneratePreviewFolder/image-6.jpg (589 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/generate-document-pages-preview/GeneratePreviewImages/generate-preview-images.zip)
{{< /tab >}}
{{< /tabs >}}

## Set the preview size

Use the `Width` and `Height` properties of [PreviewOptions](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.options/previewoptions) to get preview images of a specific size in pixels. The size is honoured for every supported document format:

*   When both `Width` and `Height` are set, every preview image has exactly that size.
*   When only one of them is set, the other is calculated from the page's aspect ratio.
*   A negative `Width` or `Height` throws `GroupDocsMergerException`.

The `Resolution` property sets the resolution of the rendered images.

{{< tabs "generate-preview-images-of-size" >}}
{{< tab "C#" >}}
```csharp
using System.IO;
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

using (Merger merger = new Merger("sample.docx"))
{
    PreviewOptions previewOption = new PreviewOptions(CreatePageStream, PreviewMode.JPEG);
    // Every preview image will be 800 pixels wide; the height follows the page's aspect ratio
    previewOption.Width = 800;
    merger.GeneratePreview(previewOption);
}

static Stream CreatePageStream(int pageNumber)
{
    // One JPEG file for each page, in the GeneratePreviewFolder folder
    Directory.CreateDirectory("GeneratePreviewFolder");
    return File.Create(Path.Combine("GeneratePreviewFolder", "image-" + pageNumber + ".jpg"));
}
```
{{< /tab >}}
{{< tab "sample.docx" >}}
{{< tab-text >}}
`sample.docx` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/generate-document-pages-preview/sample.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "generate-preview-images-of-size.zip" >}}  
```text
GeneratePreviewFolder/image-1.jpg (43 KB)
GeneratePreviewFolder/image-10.jpg (40 KB)
GeneratePreviewFolder/image-2.jpg (42 KB)
GeneratePreviewFolder/image-3.jpg (43 KB)
GeneratePreviewFolder/image-4.jpg (39 KB)
GeneratePreviewFolder/image-5.jpg (41 KB)
GeneratePreviewFolder/image-6.jpg (40 KB)
GeneratePreviewFolder/image-7.jpg (45 KB)
GeneratePreviewFolder/image-8.jpg (41 KB)
GeneratePreviewFolder/image-9.jpg (41 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/generate-document-pages-preview/GeneratePreviewImagesOfSize/generate-preview-images-of-size.zip)
{{< /tab >}}
{{< /tabs >}}

## Generate document preview with custom stream releasing delegate

{{< tabs "generate-preview-images-with-release" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.IO;
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

using (Merger merger = new Merger("sample.xlsx"))
{
    IPreviewOptions previewOption = new PreviewOptions(CreatePageStream, ReleasePageStream, PreviewMode.JPEG);
    merger.GeneratePreview(previewOption);
}

static Stream CreatePageStream(int pageNumber)
{
    // One JPEG file for each page, in the GeneratePreviewFolder folder
    Directory.CreateDirectory("GeneratePreviewFolder");
    return File.Create(Path.Combine("GeneratePreviewFolder", "image-" + pageNumber + ".jpg"));
}

static void ReleasePageStream(int pageNumber, Stream pageStream)
{
    // The image is complete once its stream is closed
    pageStream.Dispose();
    Console.WriteLine("Image file {0} is ready for preview", Path.Combine("GeneratePreviewFolder", "image-" + pageNumber + ".jpg"));
}
```
{{< /tab >}}
{{< tab "sample.xlsx" >}}
{{< tab-text >}}
`sample.xlsx` is the sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/generate-document-pages-preview/sample.xlsx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "generate-preview-images-with-release.zip" >}}  
```text
GeneratePreviewFolder/image-1.jpg (565 KB)
GeneratePreviewFolder/image-2.jpg (567 KB)
GeneratePreviewFolder/image-3.jpg (570 KB)
GeneratePreviewFolder/image-4.jpg (577 KB)
GeneratePreviewFolder/image-5.jpg (577 KB)
GeneratePreviewFolder/image-6.jpg (589 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/generate-document-pages-preview/GeneratePreviewImagesWithRelease/generate-preview-images-with-release.zip)
{{< /tab >}}
{{< /tabs >}}

{{< alert style="info" >}}
NOTE: Stream that was created over [CreatePageStream](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.common/createpagestream) delegate will be disposed automatically once after generation of preview image. If you need to implement custom image preview stream disposing you have to pass additional argument [ReleasePageStream](https://reference.groupdocs.com/merger/net/groupdocs.merger.domain.common/releasepagestream) to clean up resources.
{{< /alert >}}

