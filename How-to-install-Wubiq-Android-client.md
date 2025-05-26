Wubiq has a web application that handles the document exchanges between other web applications and connected clients. 

These are the steps required to start sharing your Android device's bluetooth printers. If you don't want to share or don't have printers, you don't need to install wubiq, you will be able to print to the other printers shared by the application or other peers. 

Contact your administrator or the application support staff. They will provide you an address to connect to the server, with a format similar to this: 

```url
http://yourhost[:port]/wubiq-server
```
## On Google Play

[<img src="https://github.com/FedericoAlcantara/wubiq/blob/master/wubiq-assets/main/wubiq-logo-android.png" height="48"/>](https://play.google.com/store/apps/details?id=net.sf.wubiq.android) can be found in the google play store in your device. Click on the icon to install it.

## Advanced: Manual installation using developer's provided apk

Sometimes there is a new version of Wubiq Android that isn't available in the Google Play store, and is available through the wubiq server.

Let's suppose that the wubiq-server is listening at http://localhost:8080 then your browser address bar might look like this: 

<img src="https://github.com/FedericoAlcantara/wubiq/blob/master/wubiq-assets/wiki/wubiq_server_02.png" />

Click on the "Install Wubiq on Android device" download the apk and install it on your device. This is an advanced installation that requires [developer mode](https://docs.pandasuite.com/essentials/mobile-publishing/android/install-app-from-unknown-sources-on-android-device/).


Once your application is running, you need to: 

  * Identify each paired printer that you wish to share. Indicate printing horizontal size for each one of them. Most of them might run with the generic driver. 
  * Set the host, port and unique id (UUID). Contact your administrator or the application support staff for these settings. 

Once installed and running, refresh the page and you should see your printers listed in the remote section of Wubiq. Run a print test page to ensure that everything is running as expected. 

Afterwards, reboot the device, wubiq will run as a service, if you need to make changes to the settings just run the wubiq configurator and restart the service. 
