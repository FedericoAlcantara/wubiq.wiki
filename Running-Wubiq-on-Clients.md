# Running Wubiq on Clients

Wubiq has a web application that handles the document exchanges between other web applications and connected clients. 

These are the steps required to start sharing your computer print services. If you don't want to share or don't have printers, you don't need to install wubiq, you will be able to print to the other printers shared by the application or other peers. 

## Server Connection

Contact your administrator or the application support staff. They will provide you an address to connect to the server, with a format similar to this: 

```
https://yourhost[:port]/wubiq-server
```

Suppose that your server is located in https://localhost and port 8080 then your browser address bar might look like the following:

<img src="https://github.com/FedericoAlcantara/wubiq/blob/master/wubiq-assets/wiki/wubiq-server_01.png" />

## Using the Installer

Since version 2.0, there are installers for Windows, MacOsX and Linux. Just click on the Download installation setup and a `wubiq-setup.jar` file will be downloaded. The setup installs the wubiq client as a service. It also installs a configurator which allows you to tweak the client behaviour.

### Windows
Right click on `wubiq-setup.jar` and open it, follow the instructions on the screen.

### MacOsX
Right click on `wubiq-setup.jar` and select open. Follow the installation instructions.

### Linux
If using a terminal, go to the folder where `wubiq.jar` is located and run:
```bash
java -jar wubiq-setup.jar
```
Follow the instructions.

**Note:** In all platforms enough administrative privileges are needed for successful installation.

## Running the Client Manually

If you don't want to use the installer, you can download the client program manually. Just click on the "Download Wubiq Client (Java required)" link. Afterwards the client can be started by simple using the command:
```bash
java -jar wubiq-client.jar -c your-server:your-port [other options]
```

Each client must be uniquely identified by an UUID that is automatically provided in case you don't use the `-u` option (not recommended). 

### Basic Options

| Option | Description |
|--------|-------------|
| `?, help` | Command line help |
| `k, kill` | Kill previous instance of the same client and do not start the client |
| `c, connections` | **New since version 1.8** Comma separated list of possible connections. Enables multiple connection address to the same wubiq server. Ideal for mobile devices which can take advantage of local connection or use remote connection when not within a local network reach |
| `h, host` | **(DEPRECATED** use c option instead) Location of the host, it must contain the protocol (e.g. https://) |
| `l, logLevel` | **New since version 2.0** The level of verbosity for log output |
| `g, groups` | **New since version 2.0** Can associate several clients into a distinctive group. This is a classification useful in application with multiple instances using the same wubiq-server |
| `p, port` | **(DEPRECATED** use c option instead) Port to access the host, defaults to 80 |
| `u, uuid` | Unique id for the client |
| `v, verbose` | Runs the client exposing a lot of detail to the console |

### Advanced Options

| Option | Description |
|--------|-------------|
| `a, app` | Application name that runs wubiq. By default is wubiq-server |
| `i, interval` | Time (in milliseconds) between polling the server for pending print jobs |
| `s, servlet` | Servlet that handles wubiq request. By default is wubiq.do |
| `w, wait` | Wait time between processing set of print jobs |

## Configuration File

All the options you need can also be defined in a `wubiq-client.properties` file. This file **must** reside in the same folder as the `wubiq-client.jar`. 

### Example Using Command Line
```bash
java -jar wubiq-client.jar -c=https://200.43.14.5:80 -u=12345 
```

### Example Using Properties File
Create a `wubiq-client.properties` containing:
```properties
connections=https://200.43.14.5
uuid=12345 
```

Then simply run:
```bash
java -jar wubiq-client.jar 
```

Once installed and running, refresh the page and you should see your printers listed in the remote section of Wubiq.
