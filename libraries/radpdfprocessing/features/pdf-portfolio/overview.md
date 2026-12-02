---
title: Overview
description: Learn how to create and manage PDF Portfolios (Collections) with RadPdfProcessing to organize multiple embedded files with structured metadata and customizable views.
page_title: PDF Portfolio
slug: radpdfprocessing-pdf-portfolio-overview
tags: pdfportfolio, pdf, collection, embedded, radpdfprocessing, schema, sorting, metadata
position: 0
components: [pdfprocessing]
---

# PDF Portfolio - Overview

|Minimum Version|Q1 2026 (version 2026.1.402)|
|----|----|

PDF Portfolios (also known as PDF Collections or PDF Packages) organize multiple embedded files within a single PDF with a structured user interface showing file metadata in columns (details view) or icons (tile view). PDF 1.7 introduced this feature.

**RadPdfProcessing** provides a comprehensive API for creating and configuring PDF Portfolios through the `RadFixedDocument.Portfolio` property. A portfolio enhances the presentation of [Embedded File Streams]({%slug radpdfprocessing-embedded-file-streams-overview%}) by defining a schema of metadata columns, sort order, and a preferred view mode.

## Overview

A PDF Portfolio provides the following capabilities:

* **Schema definition**—Define custom fields (columns) that describe the embedded files: text, date, and number fields, and built-in fields like file name, size, and dates.
* **Sorting**—Specify how the embedded files are ordered using one or more sort keys.
* **View modes**—Choose between a details view (multi-column table), tile view (icon-based), or hidden mode.
* **Initial document**—Designate which embedded file is displayed when the portfolio is first opened.
* **Per-file metadata**—Assign custom field values to each embedded file through the `CollectionItems` property.

## Requirements

NuGet packages:

|.NET Framework|.NET Standard-compatible|
|---|---|
|`Telerik.Windows.Documents.Fixed`|`Telerik.Documents.Fixed`|

To use PDF Portfolios, verify the following:

* The `Portfolio.IsEnabled` property must be set to `true`.
* The document must contain at least one [Embedded File]({%slug radpdfprocessing-embedded-file-streams-overview%}).
* The portfolio schema must have at least one field defined for meaningful presentation.

For a detailed description of each class, property, and method in the PDF Portfolio API, see [PortfolioCollection]({%slug radpdfprocessing-pdf-portfolio-portfoliocollection%}).

## Example Implementation

The following example shows how to create a PDF Portfolio with a fully configured schema, sorting, and per-file metadata modeling an email-like collection of embedded files.

![PdfProcessing PDF Portfolio](images/pdf-processing-pdf-portfolio.png)

<snippet id='libraries-pdf-features-pdf-portfolio-overview-create-email-portfolio'/>

## See Also

* [PortfolioCollection]({%slug radpdfprocessing-pdf-portfolio-portfoliocollection%})
* [Embedded File Streams]({%slug radpdfprocessing-embedded-file-streams-overview%})
* [EmbeddedFilesCollection]({%slug radpdfprocessing-embeddedfilescollection%})
* [RadFixedDocument]({%slug radpdfprocessing-model-radfixeddocument%})
