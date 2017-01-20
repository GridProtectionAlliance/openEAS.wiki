[Previous Step](Generating and Using the Installer)

Data stored in the openXDA database by the MAService can be displayed in the PQ Dashboard through a few simple steps.

To build a webpage for MAService data, locate the file "EASServiceTemplate.aspx" in the Open PQ Dashboard solution.  Copy and paste this page, then change the name to match the name of your service, e.g., "MAService.aspx" as shown below:

![PQDash Files Image](http://www.gridprotectionalliance.org/images/products/openEAS/pqdwebpage2.png)

To make this process easy, only the openEAS service name and table name is required. Logic in the Open PQ Dashboard takes care of the rest. Therefore, in the file "MAService.aspx" change the template default "ServiceName" which is the page title from "EAS Details" a title that's appropriate (e.g., MAS Details) and the table name from "SandBoxResult" to "MAServiceResult" as shown below:

![PQDash Files Image](http://www.gridprotectionalliance.org/images/products/openEAS/masdetail3.png)

Finally, you need to associate an icon (image file) with your analytic in the PQ Dashboard. This is done by placing an image in the ..\PQDashboard\images folder named the same as your service name.  e.g., MAService.png






***

[Home](Home) --- [Benefits](Benefits) 