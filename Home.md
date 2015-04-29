# cyEZVis Doc

![](http://cl.ly/anlP/calvr-gal.png)

# Quick Start Guide
___cyEZVis___ is a Cytoscape App for version 3.2.1 and later.  It simply send all node and edge view information as cyEZVis UDP packets to CalVR system.

## Requirements
* Latest version of JDK __8__
* Maven 3.3+
* Running instance of [CalVR](http://ivl.calit2.net/wiki/index.php/CalVR)
  * __[EZVis plugin]() should be enabled__
* [Cytoscape 3.2.1+]()

### For Mac Users
It is a bit tricky to install CalVR on Mac because of lots of dependency.  Here is the step-by-step instruction how to setup CalVR on Mac:

* [CalVR and EZVis on Mac](https://docs.google.com/document/d/19NtsdJbH4NBVx075d_B7bA1DW5ELkWNMf07AXehrmzI/edit?usp=sharing)

## Build and Run
* Install  [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
* Install [Maven](https://maven.apache.org/) (for building).
* Install [Cytoscape](http://www.cytoscape.org/download.php).  Note that to develop this application, you DO NOT have to build Cytoscape itself.  Simply download and run installer.

* Clone this repository
* Build using Maven:
```bash
cd cyEZVis
mvn clean install
```

### Change IP Address and Port
Default IP address and port are:

* IP Address: ___127.0.0.1___
* Port number: ___16667___

To change these, you can use standard property dialog in Cytoscape: 

1. Select ___Edit --> Preferences ---> Properties...___
1. Click ___Add___ and set the following:
  * ___calvr.ip___
  * ___calvr.port___

![](https://dl.dropboxusercontent.com/u/161833/calvr-props.png)

 
```
mvn clean install
cp target/mugic-0.1.1.jar ~/CytoscapeConfiguration/3/apps/installed
```

## Using cyMUGIC
Simply run CalVR and Cytoscape.

* Load any network
* Visualize it
* ___App-->CalVR-->Send Current Network View
* Double-right-click on CalVR window to show menu
* ___View All__ to fit the network view.