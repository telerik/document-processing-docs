---
title: Create a Table of Contents for Merged PDF Documents
description: Learn how to merge multiple PDF files into a single document and then generate a clickable Table of Contents (TOC) that links to the first page of each merged document.
type: how-to
page_title: How to Create a Table of Contents After Merging PDF Documents with RadPdfProcessing
slug: create-toc-for-merged-pdf-radpdfprocessing
tags: radpdfprocessing, pdf, toc, merge, fixedcontenteditor, document, processing, table
res_type: kb
ticketid: 1711193
---

## Environment

| Version | Product | Author |
| --- | --- | ---- |
| 2026.1.304 | RadPdfProcessing | [Yoan Karamanov](https://www.telerik.com/blogs/author/yoan-karamanov) |

## Description

This article describes how to merge multiple PDF documents into a single file and then add a Table of Contents (TOC) page at the beginning of the merged document. Each TOC entry is a clickable link that navigates to the first page of the respective source document.

## Solution

This example uses a .NET 8 console application and the 2026.1.304 cross-platform packages. You need the .NET 8 SDK and a trial or commercial license that covers this version.

1. Create a console project and add the packages. Run these commands at a command prompt:

    ```powershell
    dotnet new console -n PdfTocExample -f net8.0
    cd PdfTocExample
    dotnet add package Telerik.Documents.Core --version 2026.1.304
    dotnet add package Telerik.Documents.Fixed --version 2026.1.304
    dotnet add package Telerik.Licensing --version 1.7.0
    ```

1. [Set up the license key]({%slug setting-up-license-key%}) for your project. Do not commit the license key to source control.
1. Create an input folder, such as `C:\PdfMerge\Input`, and place the PDF files you want to merge in that folder. The example uses PDF files in this folder only, not in its subfolders.
1. Replace the contents of `Program.cs` with the following code.

**Example 1: Merge PDF Files and Create a TOC**

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using Telerik.Documents.Primitives;
using Telerik.Windows.Documents.Fixed.FormatProviders.Pdf;
using Telerik.Windows.Documents.Fixed.Model;
using Telerik.Windows.Documents.Fixed.Model.Actions;
using Telerik.Windows.Documents.Fixed.Model.Annotations;
using Telerik.Windows.Documents.Fixed.Model.ColorSpaces;
using Telerik.Windows.Documents.Fixed.Model.Editing;
using Telerik.Windows.Documents.Fixed.Model.Navigation;

class Program
{
    private const double Margin = 40;
    private const double RowHeight = 24;
    private static readonly TimeSpan Timeout = TimeSpan.FromMinutes(1);

    static void Main(string[] args)
    {
        if (args.Length != 2 || !Path.IsPathFullyQualified(args[0]) ||
            !Path.IsPathFullyQualified(args[1]))
        {
            throw new ArgumentException("Enter the full input folder and output file paths.");
        }

        MergePdfFiles(args[0], args[1]);
        Console.WriteLine($"Created {args[1]}");
    }

    static void MergePdfFiles(string sourceDirectory, string outputFile)
    {
        string[] pdfFiles = Directory.GetFiles(sourceDirectory, "*.pdf")
            .OrderBy(path => path, StringComparer.OrdinalIgnoreCase)
            .ToArray();

        if (pdfFiles.Length == 0)
        {
            throw new InvalidOperationException("The input folder contains no PDF files.");
        }

        RadFixedDocument mergedDocument = new RadFixedDocument();
        PdfFormatProvider formatProvider = new PdfFormatProvider();
        var documentStartPages = new List<(string Name, int PageIndex)>();
        var inputStreams = new List<FileStream>();

        try
        {
            foreach (string pdfFile in pdfFiles)
            {
                FileStream inputStream = File.OpenRead(pdfFile);
                inputStreams.Add(inputStream);
                RadFixedDocument sourceDocument = formatProvider.Import(inputStream, Timeout);

                if (sourceDocument.Pages.Count == 0)
                {
                    throw new InvalidOperationException($"The PDF has no pages: {pdfFile}");
                }

                int startPageIndex = mergedDocument.Pages.Count;
                mergedDocument.Merge(sourceDocument);
                documentStartPages.Add((Path.GetFileNameWithoutExtension(pdfFile), startPageIndex));
            }

            CreateToc(mergedDocument, documentStartPages);

            using (FileStream outputStream = new FileStream(
                outputFile, FileMode.CreateNew, FileAccess.Write))
            {
                formatProvider.Export(mergedDocument, outputStream, Timeout);
            }
        }
        finally
        {
            foreach (FileStream inputStream in inputStreams)
            {
                inputStream.Dispose();
            }
        }
    }

    static void CreateToc(
        RadFixedDocument document,
        List<(string Name, int PageIndex)> documentStartPages)
    {
        RadFixedPage firstTocPage = new RadFixedPage();
        int entriesPerPage = (int)((firstTocPage.Size.Height - 2 * Margin) / RowHeight);
        int tocPageCount = (documentStartPages.Count + entriesPerPage - 1) / entriesPerPage;

        for (int pageIndex = 0; pageIndex < tocPageCount; pageIndex++)
        {
            document.Pages.Insert(pageIndex, pageIndex == 0 ? firstTocPage : new RadFixedPage());
        }

        for (int entryIndex = 0; entryIndex < documentStartPages.Count; entryIndex++)
        {
            var entry = documentStartPages[entryIndex];
            RadFixedPage tocPage = document.Pages[entryIndex / entriesPerPage];
            int targetPageIndex = entry.PageIndex + tocPageCount;
            double y = Margin + (entryIndex % entriesPerPage) * RowHeight;

            Block block = new Block();
            block.GraphicProperties.FillColor = new RgbColor(255, 5, 99, 193);
            block.InsertText($"{entry.Name} - Page {targetPageIndex + 1}");
            Size blockSize = block.Measure();

            if (blockSize.Width > tocPage.Size.Width - 2 * Margin || blockSize.Height > RowHeight)
            {
                throw new InvalidOperationException(
                    $"The TOC entry for '{entry.Name}' does not fit. Shorten the filename.");
            }

            FixedContentEditor editor = new FixedContentEditor(tocPage);
            editor.Position.Translate(Margin, y);
            editor.DrawBlock(block);

            Location destination = new Location { Page = document.Pages[targetPageIndex] };
            GoToAction action = new GoToAction { Destination = destination };
            Link link = tocPage.Annotations.AddLink(action);
            link.Rect = new Rect(Margin, y, blockSize.Width, blockSize.Height);
        }
    }
}
```

1. Run the application with the full input folder path and a new output file path. For example:

    ```powershell
    dotnet run -- "C:\PdfMerge\Input" "C:\PdfMerge\MergedOutput.pdf"
    ```

    Create the output folder first, and choose a file outside the input folder. The example does not overwrite an existing output file. To run it again, choose a new output filename.

1. Open the output PDF in a PDF viewer and select a TOC entry. The entry opens the first page of the corresponding input PDF.

For example, if `A.pdf` and `B.pdf` each contain one page and the TOC fits on one page, the entries show pages 2 and 3.

## Notes

* The example sorts input files by filename and keeps their streams open until export finishes. This lets the document access image resources during export.
* The `documentStartPages` list stores each source document's zero-based start index. After all TOC pages are inserted, the example adds their count to each index.
* Each [Block]({%slug radpdfprocessing-editing-block%}) displays a filename and a one-based physical page number. A [link annotation]({%slug radpdfprocessing-model-annotations-links%}) points to the same page.
* Each entry occupies one line. If an entry does not fit, shorten the corresponding filename and run the example again.
* The timeout is one minute per import or export. Increase `Timeout` if your documents need more time.

## See Also

* [Merge PDF Documents]({%slug merge-pdf-documents%})
* [RadFixedDocument]({%slug radpdfprocessing-model-radfixeddocument%})
* [FixedContentEditor]({%slug radpdfprocessing-editing-fixedcontenteditor%})
* [Block]({%slug radpdfprocessing-editing-block%})
* [Link Annotations]({%slug radpdfprocessing-model-annotations-links%})
