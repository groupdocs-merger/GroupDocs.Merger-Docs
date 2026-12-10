---
id: licensing-and-subscription
url: merger/net/licensing-and-subscription
title: Licensing and Subscription
weight: 9
description: "The evaluation version of GroupDocs.Merger for .NET runs every operation, keeps at most 3 pages, sheets, slides or files of each result and adds an evaluation badge. Learn how the limits work and how to set a license."
keywords: Free Trial, Temporary License for evaluation, evaluation limits, trial page limit, evaluation badge, license, metered license
productName: GroupDocs.Merger for .NET
hideChildren: False
toc: true
---

Sometimes, to study the system better, you want to dive into the code as fast as possible. To make this easier, GroupDocs.Merger offers a Free Trial and a 30-day Temporary License for evaluation and provides different purchase plans.

{{< alert style="info" >}}
Note that there are a number of general policies and practices that guide you on how to evaluate, properly license, and purchase our products. You can find them in the ["Purchase Policies and FAQ"](https://purchase.groupdocs.com/policies) section.
{{< /alert >}}

## Free Trial or Temporary License

You can try GroupDocs.Merger without buying a license.

### Free Trial

The evaluation version is the same as the purchased one – the evaluation version simply becomes licensed when you set the license. You can set the license in a number of ways that are described in the next sections of this article.

GroupDocs.Merger runs in evaluation mode until a valid license is applied: when no license is set, or when the license is invalid or expired. A [metered license](#setting-metered-license) counts as a valid license.

In evaluation mode, every operation works, with these limitations:

* At most 3 pages are kept in each resulting document, and you choose which ones. See [Page limit](#page-limit).
* The resulting document carries an evaluation badge. See [Evaluation badge](#evaluation-badge).

There is no limit on the number of operations you can run in evaluation mode.

{{< alert style="info" >}}
To check the full result for your own documents, with every page and no evaluation badge, request a free 30-day [temporary license](https://purchase.groupdocs.com/temporary-license).
{{< /alert >}}

### Page limit

A trial operation gives up to 3 pages in each resulting document. Page selection works the same as with a license, so you can work with any pages of a document, not only the first ones. The following examples show what a trial operation gives.

#### Extract a range of pages

When you extract a range of pages, you get the first 3 pages of the range. The following example asks for pages 5 to 8 and gives pages 5, 6 and 7:

```csharp
using (Merger merger = new Merger("sample.pdf"))
{
    merger.ExtractPages(new ExtractOptions(5, 8));
    merger.Save("./result.pdf");
}
```

#### Extract a list of pages

When you list pages, you get the first 3 pages of the list. The following example asks for pages 2, 4, 5 and 7 and gives pages 2, 4 and 5:

```csharp
using (Merger merger = new Merger("sample.pdf"))
{
    merger.ExtractPages(new ExtractOptions(new int[] { 2, 4, 5, 7 }));
    merger.Save("./result.pdf");
}
```

#### Join documents

When you join documents, you get the first 3 pages of the joined document. If the first document already has 3 pages or more, the pages of the other documents are not included.

#### Split a document

A split gives up to 3 documents, with up to 3 pages each.

#### Good to know

* **The limit applies to the result.** The operation runs as it does with a license, and then the first 3 pages of the result are kept. For example, when you move the last page of a document to the front, you get that page and the next 2.
* **Every operation.** The limit works the same way for removing, swapping, moving and rotating pages, for password operations and for importing documents.
* **Page numbers.** You can ask for any page that the document has, such as page 8 of an 8-page document. The document information reports the real number of pages.
* **What counts as a page.** A page is a slide for presentations, a sheet for spreadsheets and a frame for multi-frame images such as TIFF. When you join files that have no pages, such as text, images or audio files, the first 3 files are joined, and an archive keeps its first 3 files.
* **Previews.** A preview is generated for up to 3 pages.

### Evaluation badge

The resulting document carries an evaluation badge, a "Created with evaluation version of GroupDocs.Merger" line. Its look depends on the format: for example, a text line on each page, a header in a Word document, or an extra "Evaluation Warning" sheet in a spreadsheet.

A license removes the evaluation badge. To check a document without it, use a [temporary license](https://purchase.groupdocs.com/temporary-license).

### Temporary License

If you wish to test GroupDocs.Merger without the limitations of the trial version, you can also request a 30-day Temporary License. For more details, see the ["Get a Temporary License"](https://purchase.groupdocs.com/temporary-license) page.

## How to set a license

{{< alert style="info" >}}
You can find pricing information on the ["Pricing Information"](https://purchase.groupdocs.com/pricing/merger/net) page.
{{< /alert >}}

The license file contains details such as the product name, number of developers it is licensed to, subscription expiry date and so on. It contains the digital signature, so don't modify the file. Even inadvertent addition of an extra line break into the file will invalidate it. You need to set a license before utilizing GroupDocs.Merger API if you want to avoid its evaluation limitations.
The license can be loaded from a file or stream object. The easiest way to set a license is to put the license file in the same folder as the GroupDocs.Merger.dll file and specify the file name, without a path, as shown in the examples below.

### Setting License from File

The code below will explain how to set product license.

{{< tabs "set-license-from-file" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;
// ...

// For complete examples and data files, please go to https://github.com/groupdocs-merger/GroupDocs.Merger-for-.NET
// Setup license.
License license = new License();
license.SetLicense("GroupDocs.Merger.lic");
```
{{< /tab >}}
{{< /tabs >}}

### Setting License from Stream

The following example shows how to load a license from a stream.

{{< tabs "set-license-from-stream" >}}
{{< tab "C#" >}}
```csharp
using System.IO;
using GroupDocs.Merger;
// ...

// For complete examples and data files, please go to https://github.com/groupdocs-merger/GroupDocs.Merger-for-.NET
using (FileStream fileStream = File.OpenRead("GroupDocs.Merger.lic"))
{
    License license = new License();
    license.SetLicense(fileStream);
}
```
{{< /tab >}}
{{< /tabs >}}

{{< alert style="warning" >}}
`SetLicense` reports a license it cannot load instead of leaving the product in evaluation mode silently:

* `SetLicense(string)` looks for the file at the given path, then next to the application's assemblies, then in the current directory. If the file is not found, it throws `InvalidOperationException` ("License not found: …"). A null or empty path throws `ArgumentException`.
* `SetLicense(Stream)` throws `ArgumentNullException` when the stream is null or empty.

A license that is invalid or expired does **not** lift the [evaluation limits](#free-trial): GroupDocs.Merger stays in evaluation mode.
{{< /alert >}}

{{< alert style="info" >}}Calling [License](https://reference.groupdocs.com/merger/net/groupdocs.merger/license).[SetLicense](https://reference.groupdocs.com/merger/net/groupdocs.merger/license/setlicense) multiple times is not harmful but simply wastes processor time. If you are developing a Windows Forms or console application, call License.SetLicense in your startup code, before using GroupDocs.Merger classes.  
When developing an ASP.NET application, you can call License.SetLicense from the Global.asax.cs (Global.asax.vb) file in the Application\_Start protected method. It is called once when the application starts.  
Do not call [License](https://reference.groupdocs.com/merger/net/groupdocs.merger/license).[SetLicense](https://reference.groupdocs.com/merger/net/groupdocs.merger/license/setlicense) from within Page\_Load methods since it means the license will be loaded every time a web page is loaded.
{{< /alert >}}

### Setting Metered License

{{< alert style="info" >}}You can also set [Metered](https://reference.groupdocs.com/merger/net/groupdocs.merger/metered) license as an alternative to license file. It is a new licensing mechanism that will be used along with existing licensing method. It is useful for the customers who want to be billed based on the usage of the API features. For more details, please refer to [Metered Licensing FAQ](https://purchase.groupdocs.com/faqs/licensing/metered) section.{{< /alert >}}
Here are the simple steps to use the `Metered` class.

1. Create an instance of [Metered](https://reference.groupdocs.com/merger/net/groupdocs.merger/metered) class.
2. Pass public & private keys to [SetMeteredKey](https://reference.groupdocs.com/merger/net/groupdocs.merger/metered/setmeteredkey) method.
3. Do processing (perform task).
4. call method [GetConsumptionQuantity](https://reference.groupdocs.com/merger/net/groupdocs.merger/metered/getconsumptionquantity) of the `Metered` class.
5. It will return the amount/quantity of API requests that you have consumed so far.
6. call method [GetConsumptionCredit](https://reference.groupdocs.com/merger/net/groupdocs.merger/metered/getconsumptioncredit) of the [Metered](https://reference.groupdocs.com/merger/net/groupdocs.merger/metered) class.
7. It will return the credit that you have consumed so far.

Following is the sample code demonstrating how to use [Metered](https://reference.groupdocs.com/merger/net/groupdocs.merger/metered) class.

{{< tabs "set-metered-license" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Merger;
// ...

// For complete examples and data files, please go to https://github.com/groupdocs-merger/GroupDocs.Merger-for-.NET
string publicKey = ""; // Your public license key
string privateKey = ""; // Your private license key

Metered metered = new Metered();
metered.SetMeteredKey(publicKey, privateKey);

// Get amount (MB) consumed
decimal amountConsumed = Metered.GetConsumptionQuantity();
Console.WriteLine("Amount (MB) consumed: " + amountConsumed);

// Get count of credits consumed
decimal creditsConsumed = Metered.GetConsumptionCredit();
Console.WriteLine("Credits consumed: " + creditsConsumed);
```
{{< /tab >}}
{{< /tabs >}}
