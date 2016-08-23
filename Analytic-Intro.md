[Previous Step](Customize Output DB)

The purpose of the openEAS is to rapidly develop of an automated Windows Service that can invoke an externally created DLL.  The analytics in the DLL would use event data in openXDA for input.  The results returned by the DLL would be saved in an openXDA results table.

Using the openECA template requires planning / design to enable sending data to and retrieving data from the analytic.  The general steps are:

* Develop your DLL that takes inputs (typically as arrays of values) and produces outputs (typically scalar values)
* Develop the logic for invoking your DLL in openEAS.  The default logic is to process all events in openEAS soon after they are available in openXDA
* Construct the DLL input arrays from the event data in openXDA
* Invoke the DLL
* Handle DLL results -- saving them in openXDA (DLL ID (openECA instance ID), EventID, Result-key, Result-value)
* Optionally provide notifications -- such as an email -- based on these results.
* Display the results saved in openXDA in the PQ Dashboard

### Typical Input Arrays
* Time-domain voltage by phase 
* Time-domain current by phase 
* RMS voltages for each cycle
* RMS currents for each cycle

### Typical Output Values (key-value pairs)
* "Fail flag" for the analytic process
* "Have valid results" for the analytic process
*  ... plus the scalar results.

[Next Step](Adding your DLL)

***

[Home](Home) --- [Benefits](Benefits) --- [Installation Home](Installation Intro)
