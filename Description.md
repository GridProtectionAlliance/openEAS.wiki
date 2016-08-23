openEAS is a Visual Studio development template for a Windows Service that embeds an externally developed DLL (such as one from MatLab) within a platform that can obtain input data from openXDA and store analytic results to openXDA for display in other tools -- such as EPRI Open PQ Dashboard.

openEAS is designed to facilitate and simplify the process of incorporating research-grade analytics into openXDA while isolating openXDA from potential issues that could be introduced by them. Implementations of openEAS can take advantage of analytics developed in Matlab or other platforms without modifying core openXDA code. 

To demonstrate the openEAS concept and confirm that the template provided performs as expected, two implementations of openEAS have been developed with EPRI funding:

1. incipient cable fault detection
2. capacitor switching transients

Both demonstration implementations incorporate proprietary algorithms (as DLLs) developed by EPRI and their contractors in Matlab and interfaced through openEAS to openXDA for input data and to the Open PQ Dashboard to display results.

The openEAS template is developed using the concept of a ‘sandbox’, which is an isolated computing resource to protect other processes. The template code is located on Github in a file called ‘openEAS-master.zip’.

## openECA Design Approach

* Each instance of openECA contains one and only one analtyic process
* Multiple instances of openECA are implemented against a common openXDA database -- and common display tool, the Open PQ Dashboard
* Each instance of openECA executes periodically to determine if new waveform data is available for processing.  One minute is the minimum timer setting.
* Each instance of openEDCA can be monitored and/or administered remotely via its "administrator's console".  The console provides functions such as starting and stopping the service, reviewing process execution times, etc. 
* Each instance of openECA maintains its own logs



***

[Home](Home) --- [Benefits](Benefits)
