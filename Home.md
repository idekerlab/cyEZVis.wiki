# cyMugic Doc

![](http://cl.ly/anlP/calvr-gal.png)

# Quick Start Guide
___cyMugic___ is a Cytoscape App for version 3.2.1 and later.  It simply send all node and edge view information as MUGIC UDP packets to CalVR system.

## Requirements
* Latest version of JDK __8__
* Maven 3.3+
* Running instance of [CalVR](http://ivl.calit2.net/wiki/index.php/CalVR)
  * __[EZVis plugin]() should be enabled__
* [Cytoscape 3.2.1+]()

### For Mac Users
It is a bit tricky to install CalVR on Mac because of lots of dependency.  Here is the step-by-step instruction how to setup CalVR on Mac:

* [CalVR and EZVis on Mac](https://docs.google.com/document/d/19NtsdJbH4NBVx075d_B7bA1DW5ELkWNMf07AXehrmzI/edit?usp=sharing)

## Build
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