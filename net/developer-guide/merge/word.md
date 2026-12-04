---
id: merge-wordprocessing
url: merger/net/merge/word
title: Merge Word Documents
linkTitle: Merge Word documents
description: "Learn this article and check how to merge Microsoft Office Word documents in .NET applications using C# programming language."
keywords: Merge Word files, Combine DOCX files, Merge DOC files
productName: GroupDocs.Merger for .NET
weight: 40
hideChildren: True
toc: True
structuredData:
    productCode: merger
    productPlatform: net
    appName: Merge DOCX files in C#
    appDescription: Merge DOCX in a quick and efficient way using C# language and GroupDocs.Merger for .NET API, without the use of any third-party software like Microsoft or Open Office.
    howTo:
        name: How to merge DOCX files in C# 
        description: Learn how to merge DOCX files in C# language and GroupDocs.Merger for .NET API, without the use of any third-party software like Microsoft or Open Office.
        url: merger/net/merge/[TRGT_LWR]/#how-to-merge-[TRGT_LWR]-files-in-c
        steps:
        - name: Load source DOCX files 
          text: Create an instance of Merger class and pass source DOCX file path as a constructor parameter. You may specify absolute or relative file path as per your requirements. 
          imageUrl: merger/net/images/merge-files-step-1.png
          imageHeight: 157
          imageWidth: 645
        - name: Add other DOCX files
          text: Add other DOCX files you want to merge into a single document with Join method of Merger class.
          imageUrl: merger/net/images/merge-files-step-2.png
          imageHeight: 144
          imageWidth: 603
        - name: Merge DOCX files and save result 
          text: Call Merger class Save method and pass the filename for the resultant DOCX file as parameter.
          imageUrl: merger/net/images/merge-files-step-3.png
          imageHeight: 151
          imageWidth: 646
---

A word processing file contains user information in plain text or rich text format. A **plain text** file format contains unformatted text and no font or page settings can be applied. In contrast, a **rich text** file format allows formatting options such as setting fonts type, styles (bold, italic, underline, etc.), page margins, headings, bullets and numbers, and several other formatting features. The use of plain text files have reduced significantly with passage of time as there are more powerful computers and programs available to offer rich text files processing.

Common plain text file extensions and associated file formats include **TXT**, **CSV**, while file extensions for rich text documents include **DOCX**, **DOC** and **RTF**.
  
## How to merge DOCX documents

DOCX is a well-known format for Microsoft Word documents. Introduced from 2007 with the release of Microsoft Office 2007, the structure of this new Document format was changed from plain binary to a combination of XML and binary files. DOCX files can be opened with Word 2007 and lateral versions, but not with the earlier versions of MS Word which support DOC file extensions

Below is code snippet in C# that demonstrates how to merge DOCX files into single file.

{{< tabs "merge-docx-files" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
// ...

// Load the source DOCX file
using (Merger merger = new Merger("sample1.docx"))
{
    // Add another DOCX file to merge
    merger.Join("sample2.docx");
    // Merge DOCX files and save result
    merger.Save("./merged.docx");
}
```
{{< /tab >}}
{{< tab "sample1.docx" >}}
{{< tab-text >}}
`sample1.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/word/sample1.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.docx" >}}
{{< tab-text >}}
`sample2.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/word/sample2.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.docx" >}}  
```text
Binary file (DOCX, 12 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/merge/word/MergeDocxFiles/merged.docx)
{{< /tab >}}
{{< /tabs >}}

## How to merge Word documents without starting from a new page

There is an additional option for Word document joining that allows to merge those documents without page breaking between them, i.e. the last page of the initial document will be merged with the first page of the next document as one page.

Below is code snippet in C# that demonstrates how to merge DOC files into single file without starting from a new page.

{{< tabs "merge-word-documents-continuously" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

// Load the source DOC file
using (Merger merger = new Merger("sample1.doc"))
{
    // Define Word join options
    WordJoinOptions joinOptions = new WordJoinOptions();
    joinOptions.Mode = WordJoinMode.Continuous;
    // Add another DOC file to merge
    merger.Join("sample2.doc", joinOptions);
    // Merge DOC files and save result
    merger.Save("./merged.doc");
}
```
{{< /tab >}}
{{< tab "sample1.doc" >}}
{{< tab-text >}}
`sample1.doc` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/word/sample1.doc) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.doc" >}}
{{< tab-text >}}
`sample2.doc` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/word/sample2.doc) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.doc" >}}  
```text
Binary file (DOC, 32 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/merge/word/MergeWordDocumentsContinuously/merged.doc)
{{< /tab >}}
{{< /tabs >}}


## How to merge Word documents without section breaks

There is also another additional option for merging Word documents, which allows you to merge these documents without breaking sections, i.e. all sections and pages of all merged documents will be merged without breaks.

Below is code snippet in C# that demonstrates how to merge DOC files into single file without section breaks.

{{< tabs "merge-word-documents-without-section-breaks" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

// Load the source DOC file
using (Merger merger = new Merger("sample1.doc"))
{
    // Define Word join options
    WordJoinOptions joinOptions = new WordJoinOptions();
    joinOptions.Mode = WordJoinMode.DisableSectionBreaks;
    // Add another DOC file to merge
    merger.Join("sample2.doc", joinOptions);
    // Merge DOC files and save result
    merger.Save("./merged.doc");
}
```
{{< /tab >}}
{{< tab "sample1.doc" >}}
{{< tab-text >}}
`sample1.doc` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/word/sample1.doc) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.doc" >}}
{{< tab-text >}}
`sample2.doc` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/word/sample2.doc) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.doc" >}}  
```text
Binary file (DOC, 32 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/merge/word/MergeWordDocumentsWithoutSectionBreaks/merged.doc)
{{< /tab >}}
{{< /tabs >}}

## How to merge Word documents with pre-defined Compliance mode

There is an additional option for Word document joining that allows to merge those documents with pre-defined Compliance mode for the Word Ooxml formats such as .docx, .docm, .dotx, .dotm etc.

Below is code snippet in C# that demonstrates how to merge DOCX files into single file with ISO/IEC 29500:2008 Strict compliance level.

{{< tabs "merge-word-documents-with-compliance" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
using GroupDocs.Merger.Domain.Options;
// ...

// Load the source DOCX file
using (Merger merger = new Merger("sample1.docx"))
{
    // Define Word join options
    WordJoinOptions joinOptions = new WordJoinOptions();
    joinOptions.Compliance = WordJoinCompliance.Iso29500_2008_Strict;
    // Add another DOCX file to merge
    merger.Join("sample2.docx", joinOptions);
    // Merge DOCX files and save result
    merger.Save("./merged.docx");
}
```
{{< /tab >}}
{{< tab "sample1.docx" >}}
{{< tab-text >}}
`sample1.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/word/sample1.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.docx" >}}
{{< tab-text >}}
`sample2.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/word/sample2.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.docx" >}}  
```text
Binary file (DOCX, 13 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/merge/word/MergeWordDocumentsWithCompliance/merged.docx)
{{< /tab >}}
{{< /tabs >}}

## How to merge TXT files

A file with .TXT extension represents a text document that contains plain text in the form of lines. Paragraphs in a text document are recognized by carriage returns and are used for better arrangement of file contents. A standard text document can be opened in any text editor or word processing application on different operating systems. All the text contained in such a file is in human-readable format and represented by a sequence of characters.

You can combine any number of text files like shows this C# code sample:

{{< tabs "merge-txt-files" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
// ...

// Load the source TXT file
using (Merger merger = new Merger("sample1.txt"))
{
    // Add another TXT file to merge
    merger.Join("sample2.txt");
    // Merge TXT files and save result
    merger.Save("./merged.txt");
}
```
{{< /tab >}}
{{< tab "sample1.txt" >}}
{{< tab-text >}}
`sample1.txt` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/word/sample1.txt) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.txt" >}}
{{< tab-text >}}
`sample2.txt` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/word/sample2.txt) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.txt" >}}  
```text
﻿QD-1  05:15  Truck 1, route West 1: 24 cages loaded, seal 48211, driver Theo Grant.
QD-2  05:40  Truck 2, route West 2: 18 cages loaded, seal 48212.
QD-3  06:05  Truck 3, route Coast: 21 cages and 4 chilled totes, seal 48213.
QD-4  06:30  Truck 1 left 10 minutes late: one pallet had to be wrapped again.
QD-5  09:20  A late order for Harbourside Bistro added to truck 5, route West 2.
QD-6  14:00  The east side's orders now go to North Pier; Quayside dispatch closes at 22:00.
ND-1  05:30  The nig
[TRUNCATED]
```
[Download full output](/merger/net/_output_files/developer-guide/merge/word/MergeTxtFiles/merged.txt)
{{< /tab >}}
{{< /tabs >}}

## How to merge RTF files

Introduced and documented by Microsoft, the Rich Text Format (RTF) represents a method of encoding formatted text and graphics for use within applications. The format facilitates cross-platform document exchange with other Microsoft Products, thus serving the purpose of interoperability. This capability makes it a standard of data transfer between word processing software and, hence, contents can be transferred from one operating system to another without losing document formatting.

Joining multiple RTF documents into one is pretty the same as for any other formats - just specify files you want to merge and save the resultant document.

{{< tabs "merge-rtf-files" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
// ...

// Load the source RTF file
using (Merger merger = new Merger("sample1.rtf"))
{
    // Add another RTF file to merge
    merger.Join("sample2.rtf");
    // Merge RTF files and save result
    merger.Save("./merged.rtf");
}
```
{{< /tab >}}
{{< tab "sample1.rtf" >}}
{{< tab-text >}}
`sample1.rtf` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/word/sample1.rtf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "sample2.rtf" >}}
{{< tab-text >}}
`sample2.rtf` is a sample file used in this example. Click [here](/merger/net/_sample_files/developer-guide/merge/word/sample2.rtf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.rtf" >}}  
```text
Binary file (RTF, 87 KB)
```
[Download full output](/merger/net/_output_files/developer-guide/merge/word/MergeRtfFiles/merged.rtf)
{{< /tab >}}
{{< /tabs >}}

## How to merge DOCX streams

Please read the following article: [How to correctly merge DOCX streams]({{< ref "merger/net/getting-started/use-cases/how-to-correctly-merge-documents-using-csharp.md" >}})

### Code Examples

Please find more [use-cases and complete C# sources]({{< ref "merger/net/showcases.md" >}}) of our backend and frontend examples and try them for free!

### Merge Word files Live Demo

GroupDocs.Merger for .NET provides an online [**Word Merger App**](https://products.groupdocs.app/merger/word), which allows you to try it for free and check its quality and accuracy.
