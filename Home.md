<img src="https://github.com/FedericoAlcantara/wubiq/blob/master/wubiq-assets/main/wubiq-logo-256.png" height="75"/>

# Welcome to Wubiq's documentation. 

## What is Wubiq?

Wubiq is a web / client combination that allows users to share its printing services (printers). It consist of a web application companion (wubiq-server) and a client print manager (wubiq-client). After having it working as a web application, computers client can be easily added/removed by just running/stopping the provided client program. 

## How it works?

The client(s) program(s) registers to the Wubiq's server and sends the list of available PrintServices (printers), along with theirs characteristics. 

On your application side, local and remote (from clients) print services are available to print. From the application perspective **ALL** PrintService instances are local. 

On Wubiq's server local printing request are relayed to the default PrinterJob of the JVM, while remote print jobs (if needed) are serialized and sent to the correspondant client program. 

On the client(s) program(s) each print job received is deserialized and printed directly to the print service. 

## Setting up clients manually

Once you have notice that you are connected to an Wubiq enabled application, you might want to share your printer to others, and also be able to print directly to your printer regardless of where you are. 

To do that a client program must be running in the computer that handles the printer. Follow these instructions for installing the client on your computer, or if you are using an Android device that handles a wireless or usb printer. 

  * [Running Wubiq on client's computers](https://github.com/FedericoAlcantara/wubiq/wiki/Running-Wubiq-on-Clients)
  * [How to install Wubiq Android client](https://github.com/FedericoAlcantara/wubiq/wiki/Installing-Wubiq-on-Clients)

## Administrative Mode

Since version 2.0, you can enable administrative mode for Wubiq's web console. In this mode you can pause clients and purge print jobs. To enable this mode follow [this](https://github.com/FedericoAlcantara/wubiq/wiki/Enabling-Administrative-Mode) instructions.

## Developers

Learn how to take advantage of Wubiq's API and use it in your web application. 

  * [What you MUST Know About Printing](https://github.com/FedericoAlcantara/wubiq/wiki/What-you-should-know-about-Printing)
  * [Making Your Application Wubiq Aware](https://github.com/FedericoAlcantara/wubiq/wiki/Make-your-app-Wubiq-Aware)
  * [How to use Wubiq with JasperReports](https://github.com/FedericoAlcantara/wubiq/wiki/How-to-use-Wubiq-with-JasperReports)
  * [Reporting to Dot Matrix / ESCP/2 Printers](https://github.com/FedericoAlcantara/wubiq/wiki/Reporting-to-dot-matrix-ESC-P)
  * [Known Issues](https://github.com/FedericoAlcantara/wubiq/wiki/Known-issues)

## Privacy Policy

See the details of our [Privacy Policy](https://github.com/FedericoAlcantara/wubiq/wiki/Privacy-Policy).

## Terms and Conditions
See the [terms and conditions](https://github.com/FedericoAlcantara/wubiq/wiki/Terms-and-Conditions).