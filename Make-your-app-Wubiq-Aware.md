# Wubiq API Guide

While Wubiq provides the communication platform for sharing print services, you'll need to send documents to printers. Wubiq provides a useful API that will help you discover, manage and send remote and local documents to print services. 

## Installation

### Add Wubiq Libraries and Dependencies

1. Download the latest release of Wubiq and extract `wubiq-common.jar`
2. Copy it to the `lib`, `lib/ext`, or `lib/common` folder in your Tomcat (or corresponding folder in another container). It must be in the classpath available to all web applications
3. Download pdfbox and fontbox from [Apache PDFBox project](http://pdfbox.apache.org/) and copy them to the container lib
4. Deploy `wubiq-server.war` in your container. Afterward, you can see which printers are connected at `http://your-server:your-port/wubiq-server`

### Enabling PrinterJob Capture

If your application prints using `PrinterJob.getPrintJob`, you'll need to copy `wubiq-printerjob.jar` to the endorsed folder of your container or JVM:

- For Tomcat: Copy to `{tomcat-dir}/endorsed` folder (create if necessary)

That's it! You're all set!

## Development Setup

In your IDE, add a classpath reference to `wubiq-common.jar`. Note: It's not recommended to include this jar in the deployment. The download contains the up-to-date Wubiq documentation.

## API Reference

### Print Service Management

#### Getting Available Print Services
```java
PrintServiceUtils.getPrintServices()
```
Returns a list of all available print services, including local (on the server) and remote (from connected clients). This is a dynamic list that updates as printers become available.

#### Finding Printers
```java
PrintServiceUtils.findPrinter(name)
```
Returns a print service by finding a local or remote printer. For remote printers, use the syntax: `printer-name@remote-uuid`

```java
PrintServiceUtils.findPrinter(name, uuid)
```
Returns a print service by finding a local or remote printer. Pass `null` as uuid to find a local printer.

#### Printer Status Checks
```java
PrintServiceUtils.isRemote(printService)
```
Returns `true` if the print service comes from a remote connected client.

```java
PrintServiceUtils.isMobile(printService)
```
Returns `true` if the print service belongs to a mobile client.

#### PDF Utilities
```java
PdfUtils.pdfToPageable(pdfDocument)
```
Converts PDF documents to the widely supported Pageable/Printable interfaces, useful when printers don't support PDF format directly.

## Printing Examples

### Using DocPrintJob

```java
PrintService printService = PrintServiceUtils.findPrinter("HP840C@12345");
Doc doc = new SimpleDoc(document, DocFlavor.INPUT_STREAM.PDF, null);
DocPrintJob printJob = printService.createPrintJob();
PrintRequestAttributeSet requestAttributeSet = new HashPrintRequestAttributeSet();
requestAttributeSet.add(MediaSizeName.NA_LETTER);
printJob.print(doc, requestAttributeSet);
```

### Using PrinterJob

Make sure `wubiq-printerjob.jar` is in the endorsed folder before using this approach:

```java
// Initialize printer job handling (required for Wubiq integration)
PrinterJobManager.initializePrinterJob();

// Create and configure the print job
PrinterJob printerJob = PrinterJob.getPrinterJob();
PrintService printService = PrintServiceUtils.findPrinter("HP840C@12345");
PrintRequestAttributeSet requestAttributeSet = new HashPrintRequestAttributeSet();
requestAttributeSet.add(MediaSizeName.NA_LETTER);
requestAttributeSet.add(new JobName("my-print"));

// Set up the document and print
printerJob.setPageable(document);
printerJob.setPrintService(printService);
printerJob.print(requestAttributeSet);
```

For more details about printing concepts, see [What you MUST Know About Printing](https://github.com/FedericoAlcantara/wubiq/wiki/What-you-should-know-about-Printing).
