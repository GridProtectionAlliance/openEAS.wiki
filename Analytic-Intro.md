[Previous Step](Customize Output DB)

Using the openECA template requires planning / design to enable sending data to and retrieving data from the analytic.  The general steps are:

* Develop your DLL that takes inputs (typically as arrays of values) and produces outputs (typically scalar values).
* Develop the logic for invoking your DLL in openECA.  The default logic is to process all events in openECA.
* Construct the DLL input arrays from the event data in openECA
* Invoke the DLL
* Handle DLL results saving them in openXDA (DLL ID (openECA instance ID), EventID, Result-key, Result-value)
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

[Next Step]()

***

[Home](Home) --- [Benefits](Benefits) --- [Installation Home](Installation Intro)
