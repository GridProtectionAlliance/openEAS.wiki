[Previous Step](Customize App.config)

## Save Results in openXDA

An openXDA database table is used to receive data from analytic. The "MAService.sql" file under the "Data" folder in the project solution is used to create that output database table as shown below:

![Solution Explorer Image](http://www.gridprotectionalliance.org/images/products/openEAS/solutionexplorer3.png) 

To edit this file, double click on it.  As seen below, the default table name is "MAServiceResult".

![SQL Edit Image](http://www.gridprotectionalliance.org/images/products/openEAS/sqledit5.png) 

You will probably want to modify the fields in this table to include the output data from your analytic service. We recommend leaving the EventID field so the result can be tied back to the event that spawned it.

## Integrate with the PQ Dashboard

Additional changes must be made to "MAService.sql" file if output will be displayed in the EPRI's Open PQ Dashboard. 

Edit the ‘HasMAServiceResult’ function in "MAService.sql" by:
* uncommenting the function by deleting all the ‘--’ characters from the beginning of each line
* ensuring that the function returns 1 if and only if the result data is valid.

After making these changes, the procedure may look like:

![SQL Edit Image](http://www.gridprotectionalliance.org/images/products/openEAS/sqledit7.png)


[Next Step](Analytic Intro)

***

[Home](Home) --- [Benefits](Benefits) --- [Installation Home](Installation Intro)