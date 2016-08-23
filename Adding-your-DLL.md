[Previous Step](Analytic Intro)

A template which implements inclusion of a DLL is provided the Project Solution under the "Libraries" folder. There are two C# files provided.
* MAServiceSandBoxOperation.cs
* MAServiceSandBoxWriter.cs

Of course, these names can be changed to something more meaningful.  However, the examples below will continue to use these generic names.

This step requires writing code.  The best way to see how this works is by example.  

## Modifying "Sandbox Operation"

* Override "Prepare"
 * Required: No.
 * Purpose: To preposition static data from the openXDA database in memory to enhance performance.  For example, "event types" as defined in the data base.
 * Pseudo Code: create a dictionary type (look-up table) to hold key-value pairs to associate event-type-ID and event-type-name; execute a query to load this data.

![Prepare Image](http://www.gridprotectionalliance.org/images/products/openEAS/prepair.png)



* Override "Execute" -- 
![Execute Image](http://www.gridprotectionalliance.org/images/products/openEAS/execute.png)

* Override "Load" -- 
![Load Image](http://www.gridprotectionalliance.org/images/products/openEAS/load.png)


## Modifying "Sandbox Writer"


[Next Step](Dashboard Integration)

***

[Home](Home) --- [Benefits](Benefits) --- [Analytic Intro](Analytics Intro)