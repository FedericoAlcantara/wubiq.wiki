# Java Printing API Overview

To take full advantage of Wubiq, you must become familiar with the Java Printing API. While you can dig deep into it, this section will clarify the most relevant topics. 

## Core Concepts

### PrintService: Where to Print

All printing occurs through a printer device represented by a `PrintService` object. A `PrintService` exposes all the required characteristics for producing a printing output. To print, you must indicate which `PrintService` to use. The API provides several methods for acquiring a proper `PrintService`, most of them in the `PrintServiceLookup` class. 

### Attributes: How to Print

Once you have a `PrintService`, you might need to define the attributes required for printing, such as printing media, copies, color, orientation, etc. These attributes implement one or more of the following interfaces:
- `DocAttribute`
- `PrintRequestAttribute`
- `PrintJobAttribute`
- `PrintServiceAttribute`

### DocFlavor: What to Print

You can print various document types like PDF, PNG, JPG, or text documents. The document can be provided as:
- Input stream
- Byte array
- Char array
- Reader

You must specify which flavor of document you are printing. For example, a PDF read through an input stream uses `DocFlavor.INPUT_STREAM.PDF`. 

Selecting the `DocFlavor` is not that simple, because `PrintService` has clearly defined capabilities. You can have a `PrintService` that can process almost any type of `DocFlavor`, but you can also have a `PrintService` that can handle only one or two flavors. The only way to know is to ask the `PrintService` itself with `PrintService.isDocFlavorSupport()`. However, almost all `PrintService` instances are capable of handling:
- `DocFlavor.SERVICE_FORMATTED.PAGEABLE`
- `DocFlavor.SERVICE_FORMATTED.PRINTABLE`

### DocPrintJob and PrinterJob: Who Will Print

Somebody must take care of the print job. The API offers two main approaches:

1. `DocPrintJob`: The preferred way, as this implementation can route all `DocFlavor` types
2. `PrinterJob`: Limited to `DocFlavor.SERVICE_FORMATTED.PAGEABLE` and `DocFlavor.SERVICE_FORMATTED.PRINTABLE`

Wubiq can handle both printing methods.

## Implementation Examples

### Using DocPrintJob

Here's how to print a PNG image to the default printer:

```java
//Let's make a input stream out of the png image
InputStream image = new FileInputStream("my_image.png");

// Let's select the print service, in this case the default printer
PrintService printService = PrintServiceLookup.lookupDefaultPrintService();

// It is not a good practice to assume that you have a valid PrintService
if (printService == null) {
    throw new RuntimeException("Oops!, you don´t have any printer");
}

// It is a good practice to check if the selected PrintService can handle the document
if (!printService.isDocFlavorSupported(DocFlavor.INPUT_STREAM.PNG)) {
    throw new RuntimeException("Printer can't handle png´s");
}

// Now let's create the Doc object
DocAttributeSet docAttributes = new HashDocAttributeSet();
docAttributes.add(OrientationRequested.LANDSCAPE);
Doc doc = new SimpleDoc("image", DocFlavor.INPUT_STREAM, docAttributes);

// Once you have a PrintService and a Doc, you need the print job
DocPrintJob printJob = printService.createPrintJob();

// Then set the print job and print request attributes
PrintRequestAttributeSet requestAttributes = new HashPrintRequestAttributeSet();
requestAttributes.add(MediaSizeName.NA_LETTER);
printJob.print(doc, requestAttributes);
```

### Using PrinterJob with PDF

Example of printing a PDF document:

```java
// Let's gather the PrintService first
PrintService printService = PrintServiceLookup.lookupDefaultPrintService();
if (printService == null) {
    throw new RuntimeException("Printer not available");
}

// Get a new instance of PrinterJob. You must first set it up to let Wubiq handle the printing routing.
// The initialization is only required once per JVM instance, calling it multiple times is not harmful.
PrinterJobManager.initializePrinterJobManager();
PrinterJob printerJob = PrinterJob.getPrinterJob();

// Sets the print job and print request attributes
PrintRequestAttributeSet requestAttributes = new HashPrintRequestAttributeSet();
requestAttributes.add(MediaSizeName.NA_LETTER);
requestAttributes.add(OrientationRequested.LANDSCAPE);

// Open the PDF document
InputStream pdfDoc = new FileInputStream("My_Document.pdf");

// Wubiq can convert PDF to Pageable. This document must be closed after printing.
Pageable pageable = PdfUtils.INSTANCE.pdfToPageable(pdfDoc);
try {
    printerJob.setPageable(pageable);
    printerJob.print(requestAttributes);
} finally {
    PdfUtils.INSTANCE.closePageable(pageable);
}
```

## Special Considerations

### Pageable / Printable Behavior

When using `DocFlavor.SERVICE_FORMATTED`, the service formats or interprets the document sent to it. This means the same document might look different when printed from different operating systems or printers (`PrintService`). 

Best practices for printing:
- Use a PDF renderer if your printer supports PDF documents
- Avoid converting PDF to images as it doesn't produce good quality output
- Converting PDF to Pageable produces the most accepted output, but results may vary by print service implementation

### Dot Matrix / ESCP/2 Printers

Most dot matrix printers can receive print commands with Epson ESCP/2 compatible commands. Important considerations:
- Non-Windows drivers output documents with acceptable resolution
- Direct printing through Windows drivers typically provides better quality
- For dot matrix printers connected to non-Windows computers, consider using Wubiq's API with `TextPageable` for clearer and better quality printing
