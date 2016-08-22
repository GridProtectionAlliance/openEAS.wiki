## openEAS Description

openEAS provides a template development of a Windows Service using Visual Studio embed externally developed (such as in MatLab) analytic services within a platform that can obtain input data from openXDA and store analytic results to openXDA for display in other tools -- such as EPRI Open PQ Dashboard.

It is designed to facilitate and simplify the process of incorporating research-grade analytics into openXDA while isolating openXDA from potential issues that could be introduced by them. Implementations of openEAS can take advantage of analytics developed in Matlab or other platforms without modifying core openXDA code. 

To demonstrate the openEAS concept, two implementations of openEAS have been developed with EPRI funding:

1. incipient cable fault detection
2. capacitor switching transients

Both demonstration implementations incorporate proprietary algorithms developed by EPRI and their contractors in Matlab and interfaced through openEAS to openXDA and the Open PQ Dashboard using DLLs.

The openEAS template is developed using the concept of a ‘sandbox’, which is an isolated computing resource to protect other processes. The template code is located on Github in a file called ‘openEAS-master.zip’.

[Home](Home) -- [Benefits](Benefits)
