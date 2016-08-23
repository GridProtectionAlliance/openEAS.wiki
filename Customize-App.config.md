[Previous Step](Installation First Use)

## For the MAService - Edit App.config

The Project Template includes as XML file called "App.config" under the folder "MAService" in the solution explorer. This file contains several parameters than can be changed such as those for managing user security and communications buffer sizes.  

It's strongly recommended that you change the port number for communication with openXDA in this configuration from the default value of "12622" to the be unique across all systems. [Commonly used ports](https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers)  Having a unique number enables multiple instances of openEAS to run without conflicts with others who are developing openEAS analytics.

We recommended unique port numbers are are greater than 10,0000 and ones that are in sequence for your organization -- e.g., 30101, 30102, etc.

You edit "App.config" by double clicking on it.

![App.config Edit Image](http://www.gridprotectionalliance.org/images/products/openEAS/appconfigedit.png)

## For the MAServiceConsole - Edit App.config

An Administrator's Console in openEAS is dedicated to a single implementation, in this case "MAService".  Therefore the port number in the "App.config" file under the "MAServiceConsole" folder must be also be edited so that **it matches the port number used above for the service**.

[Next Step](Customize Output DB)

***

[Home](Home) --- [Benefits](Benefits) --- [Installation Home](Installation Intro)