[Previous Step](Adding-your-DLL)

Now that your dll is ready to go, you are ready to generate and run the installer for your analytic and service.

## Generating the Installer

1. In visual studio, set the build configuration to "Release".  
![Figure 1](Images/release-mode.png)  
* In the solution explorer, right-click on the openEASSetup project and select "Build"  
![Figure 2](Images/build.png)
* Go to the openEAS build folder, navigate to `Build/Output/Release/Applications/openEAS` and double-click on openEASSetup.msi
* Click "Next"  
![Figure 3](Images/install1.png)  
* Accept the license agreement and click "Next"  
![Figure 4](Images/install2.png)  
* Select which features of openEAS you want to install and click "Next"  
![Figure 5](Images/install3.png)  
* Enter the `Server name` and `Database name` for the openXDA database along with credentials for the database.  
![Figure 6](Images/install4.png)  
* Click "Next" to install the openEAS service.  
![Figure 7](Images/install5.png)  

[Next Step](Dashboard-Integration)
