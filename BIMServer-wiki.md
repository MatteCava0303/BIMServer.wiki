Welcome to the FULL GUIDE!
# How to create a BIMServer<br>
<hr>
#<span/>103
<h3>1-Download the ECLIPSE idea from the link verifying that you correctly install all the following necessary plugins<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/1.PNG|alt=octocat]]<br>
<br>(https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/2021-12/R/eclipse-modeling-2021-12-R-win32-x86_64.zip) <br>
<hr>2-Check that you have installed Maven otherwise follow the guide of the link<br>
[[https://github.com/MatteCava0303/BIMServer/blob/main/2.PNG|alt=octocat]]<br>
https://maven.apache.org/guides/getting-started/windows-prerequisites.html<br>
<hr>3-After launching and setting the ide correctly, open the Perspective on the Window and select Other<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/3.PNG|alt=octocat]]<br>
<hr>4-Select the Git perspective<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/4.PNG|alt=octocat]]<br>
<hr>5-After opening the Git perspective, right click under Git Repositories and select Clone a Git Repository ...<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/5.PNG|alt=octocat]]<br>
<hr>6-Insert the GiHub link of the BimServer code (https://github.com/opensourceBIM/BIMserver.git) and click Next<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/6.PNG|alt=octocat]]<br>
<hr>7-Once in the Local Destination screen, check the (Import all existing projects…) option and press Finish<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/7.PNG|alt=octocat]]<br>
<hr>8-After loading, the BimServer project will come out on the left and you will, then have to switch to Perspective Java to be able to view and modify it<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/8.PNG|alt=octocat]]<br>
<hr>9-To run it the first time you will have to right click on BimServerJar in the left bar and press Run As and then set Java Application<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/9.PNG|alt=octocat]]<br>
<hr>10-Then you will have to select “LocalDevBimServerStarter” which will be found in the “org.bimserver” package and if you want to give it more memory just add the command “-Xmx4g” in the VM arguments in the Arguments section.<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/10.PNG|alt=octocat]]<br>
<hr>11-After pressing Run and starting the program, the eclipse console will open and compile the program. As soon as it has finished compiling, you can verify that it works correctly by going to your browser and in the address section type the following URL: (http://localhost:8080) and you can find the interface at (http://localhost:8080/apps/console) <br>
<hr>12-After stopping the run of the project on eclipse you will have to go to the BimServer folder<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/11.PNG|alt=octocat]]<br>
<hr>13-Go to the folder path above<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/12.PNG|alt=octocat]]<br>
<hr>14-Type CMD to open the command prompt<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/13.PNG|alt=octocat]]<br>
<hr>15-The command prompt will open with already set the path on which you will have to work initially. Then type the command “mvn clean compile package -DskipTests”...Now you will have to wait a couple of minutes as there will be a build of the project.<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/14.PNG|alt=octocat]]<br>
<hr>16-After the wait, you will have produced a .jar file in the BimServerJar target folder<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/15.PNG|alt=octocat]]<br>
<hr>17-Double click on it and you will find the 2 jar files<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/16.PNG|alt=octocat]]<br>
<hr>18-Now just go to the address bar of the folders at the top and type CMD as done previously.<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/17.PNG|alt=octocat]]<br>
<hr>19-When you open the cmd you will already find yourself in the right path where you just need to type the following command "java -jar starter.jar" to start the server<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/24.PNG|alt=octocat]]<br>
<hr>20-A short loading will then begin and the following screen will open...<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/18.PNG|alt=octocat]]<br>
Clicking start starts the server<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/19.PNG|alt=octocat]]<br>
<hr>21-When it tells you that the server has been created successfully, you can click Launch Webbrowser<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/20.PNG|alt=octocat]]<br>
<hr>22-The BIMserver page will open on the browser where you can decide:<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/21.PNG|alt=octocat]]<br>
-Click on BIM VIEWS, log in and then you can manage (add, view, delete) your IFC projects<br>
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/22.PNG|alt=octocat]]<br>
-Click on CONSOLE, log in at the top, and then you will have access to a "Service Interface" with various services that will allow you to manage (add, view, delete and much more) with an efficient and optimized interface.
<br> [[https://github.com/MatteCava0303/BIMServer/blob/main/23.PNG|alt=octocat]]<br>
</span>
