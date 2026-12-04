---
id: billing-consolidator-demo
url: merger/python-net/getting-started/use-cases/demo-billing-consolidator
title: Billing Consolidator Demo
weight: 10
description: "Learn how to consolidate invoices, receipts, and supporting documents into a single PDF using GroupDocs.Merger for Python via .NET."
keywords: groupdocs, merger, python, billing, invoice, pdf, consolidation, password protection, selective pages, mixed format
productName: GroupDocs.Merger for Python via .NET
toc: true
structuredData:
  showOrganization: true
draft: false
---

{{< alert style="info" >}}
💡 Full working example available on GitHub:
[billing-consolidator-demo-using-groupdocs-merger-python](https://github.com/groupdocs-merger/billing-consolidator-demo-using-groupdocs-merger-python)
{{< /alert >}}

Billing Consolidator Demo shows how GroupDocs.Merger for Python via .NET consolidates billing documents (an invoice, a delivery note, a service report, a card receipt, a warranty agreement and the terms of sale) into a single PDF bundle. By the end of this guide you will be able to merge PDFs, join images and Word documents into a PDF, handle password‑protected sources, and select specific pages, all with a few lines of Python code.

## Overview

This use case demonstrates how to create a unified billing PDF from a primary invoice and a collection of supporting attachments. It is useful whenever a business must deliver a single, self‑contained document to customers, whether for monthly invoicing, contract fulfillment, or regulatory reporting. The tutorial covers four scenarios: basic PDF merging, mixed‑format consolidation, password‑protected handling, and selective‑page merging.

## Prerequisites

- Python 3.5 or newer on Windows, Linux or macOS.
- GroupDocs.Merger for Python via .NET (`pip install groupdocs-merger-net`).
- A license. Without one, Merger runs in evaluation mode: a result holds at most three pages and carries an evaluation notice, so the bundles below would lose pages. A temporary license is free for 30 days: see [Licensing]({{< ref "merger/python-net/getting-started/licensing-and-subscription" >}}).
- Basic familiarity with Python file I/O and context managers.

## Installation

```bash
pip install groupdocs-merger-net
```

If you prefer a virtual environment, run:

```bash
python -m venv venv
source venv/bin/activate  # on Windows use `venv\Scripts\activate`
pip install groupdocs-merger-net
```

## Repository Structure

The demo repository holds one script with the four scenarios, its sample files and the PDFs it produced:

```
Billing Consolidator Demo (Python)/
│
├── billing_consolidator_demo.py   # Main script with all examples
├── requirements.txt               # Pinned dependencies
├── documents/                     # Sample source files (PDF, JPG, DOCX)
│   ├── invoice.pdf
│   ├── invoice-protected.pdf
│   ├── delivery-note.pdf
│   ├── receipt.jpg
│   ├── service-report.pdf
│   ├── terms.pdf
│   └── warranty.docx
└── Result/                        # Generated PDFs from each example
    ├── billing-basic.pdf
    ├── billing-mixed-format.pdf
    ├── billing-protected.pdf
    └── billing-selective-pages.pdf
```

## Usage Example

Each scenario below is a complete script. It reads its files from a `documents/` folder next to the script, opens the lead invoice with `Merger`, joins the attachments, and saves the bundle next to the script.

### 1. Basic Invoice Consolidation

**When to use:** You have a primary invoice PDF and a set of additional PDFs (e.g., delivery notes, service reports) that need to be bundled.

{{< tabs "billing-basic-consolidation" >}}
{{< tab "consolidate_invoice_with_pdfs.py" >}}
```python
from groupdocs.merger import Merger

def consolidate_invoice_with_pdfs():
    invoice = "./documents/invoice.pdf"
    attachments = [
        "./documents/delivery-note.pdf",
        "./documents/service-report.pdf",
    ]
    # Open the lead invoice, then append each attachment in order
    with Merger(invoice) as merger:
        for path in attachments:
            merger.join(path)
        merger.save("./billing-basic.pdf")

if __name__ == "__main__":
    consolidate_invoice_with_pdfs()
```
{{< /tab >}}
{{< tab "documents" >}}
{{< tab-text >}}
The following sample files are used in this example: [documents/invoice.pdf](/merger/python-net/_sample_files/getting-started/use-cases/demo-billing-consolidator/documents/invoice.pdf), [documents/delivery-note.pdf](/merger/python-net/_sample_files/getting-started/use-cases/demo-billing-consolidator/documents/delivery-note.pdf), [documents/service-report.pdf](/merger/python-net/_sample_files/getting-started/use-cases/demo-billing-consolidator/documents/service-report.pdf)
{{< /tab-text >}}
{{< /tab >}}
{{< tab "billing-basic.pdf" >}}  
```text
Binary file (PDF, 820 KB)
```
[Download full output](/merger/python-net/_output_files/getting-started/use-cases/demo-billing-consolidator/consolidate_invoice_with_pdfs/billing-basic.pdf)
{{< /tab >}}
{{< /tabs >}}

**Explanation:** The `Merger` is instantiated with the lead invoice. The `join` method appends each supporting PDF in the order provided. Finally, `save` writes the merged bundle to `billing-basic.pdf`: the invoice, the two pages of the delivery note and the service report.

### 2. Mixed‑Format Attachment Consolidation

**When to use:** Your billing packet includes a photographed receipt (JPG) and a warranty agreement (DOCX) alongside PDFs.

{{< tabs "billing-mixed-format-consolidation" >}}
{{< tab "consolidate_mixed_formats.py" >}}
```python
from groupdocs.merger import Merger

def consolidate_mixed_formats():
    invoice = "./documents/invoice.pdf"
    attachments = [
        "./documents/receipt.jpg",
        "./documents/warranty.docx",
        "./documents/terms.pdf",
    ]
    with Merger(invoice) as merger:
        for path in attachments:
            # The JPG and the DOCX become PDF pages as they are joined
            merger.join(path)
        merger.save("./billing-mixed-format.pdf")

if __name__ == "__main__":
    consolidate_mixed_formats()
```
{{< /tab >}}
{{< tab "documents" >}}
{{< tab-text >}}
The following sample files are used in this example: [documents/invoice.pdf](/merger/python-net/_sample_files/getting-started/use-cases/demo-billing-consolidator/documents/invoice.pdf), [documents/receipt.jpg](/merger/python-net/_sample_files/getting-started/use-cases/demo-billing-consolidator/documents/receipt.jpg), [documents/warranty.docx](/merger/python-net/_sample_files/getting-started/use-cases/demo-billing-consolidator/documents/warranty.docx), [documents/terms.pdf](/merger/python-net/_sample_files/getting-started/use-cases/demo-billing-consolidator/documents/terms.pdf)
{{< /tab-text >}}
{{< /tab >}}
{{< tab "billing-mixed-format.pdf" >}}  
```text
Binary file (PDF, 761 KB)
```
[Download full output](/merger/python-net/_output_files/getting-started/use-cases/demo-billing-consolidator/consolidate_mixed_formats/billing-mixed-format.pdf)
{{< /tab >}}
{{< /tabs >}}

**Explanation:** The bundle takes the format of the document `Merger` opened, here PDF. The receipt photo becomes a page of its own, and the warranty agreement and the terms follow as PDF pages, so the final document opens in any PDF viewer.

### 3. Password‑Protected Invoice Handling

**When to use:** Source invoices are encrypted for compliance, and the final bundle must remain protected.

{{< tabs "billing-protected-consolidation" >}}
{{< tab "consolidate_protected_invoice.py" >}}
```python
import io

from groupdocs.merger import Merger
from groupdocs.merger.domain.options import LoadOptions, AddPasswordOptions

def consolidate_protected_invoice():
    invoice = "./documents/invoice-protected.pdf"
    attachments = ["./documents/delivery-note.pdf"]

    # Open the protected invoice with its password and join the attachments in memory
    buffer = io.BytesIO()
    with Merger(invoice, LoadOptions("Inv$2024")) as merger:
        for path in attachments:
            merger.join(path)
        merger.save(buffer)

    # Protect the bundle with a password of its own
    buffer.seek(0)
    with Merger(buffer) as merger:
        merger.add_password(AddPasswordOptions("Bill$2024"))
        merger.save("./billing-protected.pdf")

if __name__ == "__main__":
    consolidate_protected_invoice()
```
{{< /tab >}}
{{< tab "documents" >}}
{{< tab-text >}}
The following sample files are used in this example: [documents/invoice-protected.pdf](/merger/python-net/_sample_files/getting-started/use-cases/demo-billing-consolidator/documents/invoice-protected.pdf), [documents/delivery-note.pdf](/merger/python-net/_sample_files/getting-started/use-cases/demo-billing-consolidator/documents/delivery-note.pdf)
{{< /tab-text >}}
{{< /tab >}}
{{< tab "billing-protected.pdf" >}}  
```text
Binary file (PDF, 624 KB)
```
[Download full output](/merger/python-net/_output_files/getting-started/use-cases/demo-billing-consolidator/consolidate_protected_invoice/billing-protected.pdf)
{{< /tab >}}
{{< /tabs >}}

**Explanation:** `LoadOptions` supplies the password that opens the protected invoice (`Inv$2024`). The joined document is saved to a `BytesIO` buffer, which a second `Merger` opens to protect it with `AddPasswordOptions`: the bundle opens with `Bill$2024`.

### 4. Selective‑Page Consolidation

**When to use:** Supporting documents are lengthy, but only specific pages should be included.

{{< tabs "billing-selective-pages-consolidation" >}}
{{< tab "consolidate_selected_pages.py" >}}
```python
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import PageJoinOptions

def consolidate_selected_pages():
    invoice = "./documents/invoice.pdf"
    # (file path, first page, last page), pages numbered from 1
    page_picks = [
        ("./documents/delivery-note.pdf", 1, 1),  # the delivered lines, without the driver's checklist
        ("./documents/terms.pdf", 3, 3),          # only page 3 of the terms
    ]
    with Merger(invoice) as merger:
        for path, first, last in page_picks:
            merger.join(path, PageJoinOptions(first, last))
        merger.save("./billing-selective-pages.pdf")

if __name__ == "__main__":
    consolidate_selected_pages()
```
{{< /tab >}}
{{< tab "documents" >}}
{{< tab-text >}}
The following sample files are used in this example: [documents/invoice.pdf](/merger/python-net/_sample_files/getting-started/use-cases/demo-billing-consolidator/documents/invoice.pdf), [documents/delivery-note.pdf](/merger/python-net/_sample_files/getting-started/use-cases/demo-billing-consolidator/documents/delivery-note.pdf), [documents/terms.pdf](/merger/python-net/_sample_files/getting-started/use-cases/demo-billing-consolidator/documents/terms.pdf)
{{< /tab-text >}}
{{< /tab >}}
{{< tab "billing-selective-pages.pdf" >}}  
```text
Binary file (PDF, 817 KB)
```
[Download full output](/merger/python-net/_output_files/getting-started/use-cases/demo-billing-consolidator/consolidate_selected_pages/billing-selective-pages.pdf)
{{< /tab >}}
{{< /tabs >}}

**Explanation:** `PageJoinOptions` defines an inclusive page range, numbered from 1. Only the specified pages are merged: the bundle holds the invoice, page 1 of the delivery note and page 3 of the terms.

## When to Use This Approach

Use GroupDocs.Merger when one API should join PDFs, add images and Word documents to them, open and set passwords, and pick pages, without Microsoft Office, Adobe Acrobat or other external tools. It suits batch processing of invoices, regulatory document packages, and any workflow where attachments of several formats must reach the customer as one PDF.

## Common Pitfalls

- **Relative paths** are resolved against the current directory, not against the script's folder. Run the script from its own folder, or build the paths from `os.path.dirname(os.path.abspath(__file__))`.
- **A page range whose first page is after its last** (`PageJoinOptions(3, 1)`) raises `GroupDocsMergerException`. Ranges are inclusive and numbered from 1.

## Notes

- `Merger` opens and saves `io.BytesIO` streams as well as file paths, so a bundle can be built and sent without temporary files.
- The package embeds the .NET runtime it runs on: no .NET installation is needed. On Linux, install ICU; see [System requirements]({{< ref "merger/python-net/getting-started/system-requirements" >}}).
- A temporary license is valid for 30 days; production use needs a purchased license.

## FAQ

**Q: Can I merge more than 100 files in a single run?**  
A: Yes. Call `join` once for each file, in the order the bundle needs; 120 joins of the delivery note give a 241‑page PDF.

**Q: How do I check an attachment before joining it?**  
A: Open it with `Merger` and call `get_document_info()`: its `type` and `page_count` give the format and the number of pages, for example to choose the range for `PageJoinOptions`.

**Q: Is it possible to add a custom cover page before the invoice?**  
A: Yes. Open the cover page, a PDF made with any tool, with `Merger`, then `join` the invoice and the attachments after it: the document `Merger` opens comes first in the bundle.

**Q: What happens if one of the source files is corrupted?**  
A: Merger raises `FileCorruptedException` (`from groupdocs.merger.exceptions import FileCorruptedException`). To leave a damaged attachment out and keep the rest of the bundle, check each file before joining it: `get_document_info()` raises the same exception for a file Merger cannot read.

**Q: Can I stream the merged PDF directly to an HTTP response without writing to disk?**  
A: Yes. Pass an `io.BytesIO` to `save` and return `buffer.getvalue()` in your web framework's response. The password‑protected example saves to a buffer the same way.

## See Also

- [GroupDocs.Merger API Reference for Python via .NET](https://reference.groupdocs.com/merger/python-net/)
- [Official Documentation – Getting Started](https://docs.groupdocs.com/merger/python-net/)
- [GitHub Repository – Billing Consolidator Demo](https://github.com/groupdocs-merger/billing-consolidator-demo-using-groupdocs-merger-python)
