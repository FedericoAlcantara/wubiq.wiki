# Using JasperReports with Wubiq

JasperReports is a popular printing engine in Java that can be easily integrated with your application. Once installed, your application can process client requests and produce reports that can be routed through Wubiq's platform. JasperReports allows you to:
- Generate PDF reports
- Print through Pageable/Printable interface

## PDF Generation Method

Using `JasperExportManager` you can produce a PDF object that can be printed to appropriate `PrintService(s)`. This is the preferred method as it provides excellent output quality for most cases.

### Example: Printing PDF Reports

```java
// Fill the report
JasperPrint jasperPrint = JasperFillManager.fillReport("MyReport.jasper", new HashMap());

// Export it to a PDF file
ByteArrayInputStream pdf = JasperExportManager.exportToPdf(jasperPrint);

// Print it using Java Print Services
PrintService printService = PrintServiceLookup.lookupDefaultPrintService();
Doc doc = new SimpleDoc(pdf, DocFlavor.INPUT_STREAM.PDF, null);
PrintRequestAttributeSet attributes = new HashPrintRequestAttributeSet();
attributes.add(MediaSizeName.NA_LETTER);
DocPrintJob printJob = printService.createPrintJob();
printJob.print(doc, attributes);
```

For more details about printing considerations, see [What you MUST Know About Printing](https://github.com/FedericoAlcantara/wubiq/wiki/What-you-should-know-about-Printing).

## Pageable Method

You might be using an application with JasperReports or any other program that prints directly through a printer job. You can convert a Jasper report to Pageable format and print it using either Jasper Print Services or Printer Job.

### Why Use Pageable?
- Some printer drivers can't handle PDF format
- All printing devices support Pageable and Printable elements
- Provides wider compatibility across different printing systems

### Example: Printing with Pageable

```java
// Fill the report
JasperPrint jasperPrint = JasperFillManager.fillReport("MyReport.jasper", new HashMap());

// Export it to a PDF file
ByteArrayInputStream pdf = JasperExportManager.exportToPdf(jasperPrint);

// Convert it to Pageable
Pageable pageable = PdfUtils.convertToPageable(jasperPrint);

// Print it using Java Print Services
PrintService printService = PrintServiceLookup.lookupDefaultPrintService();
Doc doc = new SimpleDoc(pageable, DocFlavor.SERVICE_FORMATTED.PAGEABLE, null);
PrintRequestAttributeSet attributes = new HashPrintRequestAttributeSet();
attributes.add(MediaSizeName.NA_LETTER);
DocPrintJob printJob = printService.createPrintJob();
printJob.print(doc, attributes);
```

### Important Note
While PDF direct printing is the preferred method for best output quality, Pageable/Printable offers the most compatible way to print. You might want to consider using Pageable/Printable as your default printing method if you need to support a wide range of printer devices.
