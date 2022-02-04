Welcome to the BIMServer wiki!
#--->COMPLETE GUIDE<---
# How to create a BIMServer...
1-Download the ECLIPSE idea from the link verifying that you correctly install all the following necessary plugins<br>
2-Check that you have installed Maven otherwise follow the guide of the link
https://maven.apache.org/guides/getting-started/windows-prerequisites.html
3-After launching and setting the ide correctly, open the Perspective on the Window and select Other
4-Select the Git perspective
5-After opening the Git perspective, right click under Git Repositories and select Clone a Git Repository ...
6-Insert the GiHub link of the BimServer code (https://github.com/opensourceBIM/BIMserver.git) and click Next
7-Once in the Local Destination screen, check the (Import all existing projects…) option and press Finish
8-After loading, the BimServer project will come out on the left and you will, then have to switch to Perspective Java to be able to view and modify it
9-To run it the first time you will have to right click on BimServerJar in the left bar and press Run As and then set Java Application
10-Then you will have to select “LocalDevBimServerStarter” which will be found in the “org.bimserver” package and if you want to give it more memory just add the command “-Xmx4g” in the VM arguments in the Arguments section.
11-After pressing Run and starting the program, the eclipse console will open and compile the program. As soon as it has finished compiling, you can verify that it works correctly by going to your browser and in the address section type the following URL: http: // localhost : 8080. and you can find the interface at http: // localhost: 8080 / apps / console
12-After stopping the run of the project on eclipse you will have to go to the BimServer folder
13-Go to the folder path above
14-Type CMD to open the command prompt
15-The command prompt will open with already set the path on which you will have to work initially. Then type the command “mvn clean compile package -DskipTests”...Now you will have to wait a couple of minutes as there will be a build of the project.
16-After the wait, you will have produced a .jar file in the BimServerJar target folder
17-Double click on it and you will find the 2 jar files
18-Now just go to the address bar of the folders at the top and type CMD as done previously.
19-When you open the cmd you will already find yourself in the right path where you just need to type the following command "java -jar starter.jar" to start the server
20-A short loading will then begin and the following screen will open...Clicking start starts the server
21-When it tells you that the server has been created successfully, you can click Launch Webbrowser
22-The BIMserver page will open on the browser where you can decide:
-Click on BIM VIEWS, log in and then you can manage (add, view, delete) your IFC projects
-Click on CONSOLE, log in at the top, and then you will have access to a "Service Interface" with various services that will allow you to manage (add, view, delete and much more) with an efficient and optimized interface.
