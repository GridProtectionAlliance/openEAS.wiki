[Previous Step](Customize App.config)

## Save Results in openXDA

An openXDA database table is used to receive data from analytic. The "MAService.sql" file under the "Data" folder in the project solution is used to create that output database table as shown below:

![Solution Explorer Image](http://www.gridprotectionalliance.org/images/products/openEAS/solutionexplorer3.png) 

To edit this file, double click on it.  As seen below, the default table name is "MyResult".  This should be changed to something meaningful such as "PennCableResult" or "YaleCapResult"

![SQL Edit Image](http://www.gridprotectionalliance.org/images/products/openEAS/sqledit1.png) 

## Integrate with the PQ Dashboard

Additional changes must be made to "MAService.sql" file if output will be displayed in the EPRI's Open PQ Dashboard. 

Edit the ‘HasMAServiceResult’ function in "MAService.sql" by:
* uncommenting the function by deleting all the ‘--’ characters from the beginning of each line
* changing the name of the stored procedure to something meaningful. e.g., from "HasMAServiceResult" to "HasYaleCapResult".  It's changed below to "HasMyResult".
* changing the name of the output table to that which was created above. It's changed below to 'MyResult".

After making these changes, the procedure looks like:

![SQL Edit Image](http://www.gridprotectionalliance.org/images/products/openEAS/sqledit4.png) 

Note that this SQL function can be used as-is or can be modified to return a value based on some other specified event criteria. 


[Next Step](Analytic Intro)

***

[Home](Home) --- [Benefits](Benefits) --- [Installation Home](Installation Intro)