![](https://www.google.com/imgres?imgurl=http%3A%2F%2Fwww.scuolatwain.it%2Fwp-content%2Fuploads%2F2016%2F06%2Fcielo-004.jpg&imgrefurl=http%3A%2F%2Fwww.scuolatwain.it%2Fperche-il-cielo-e-azzurro%2F&tbnid=P-Vz8dueSS7fpM&vet=12ahUKEwjaocih8eX1AhVR77sIHaheDiYQMygCegUIARDbAQ..i&docid=DlMC8xPKwFbePM&w=1600&h=900&q=cielo&ved=2ahUKEwjaocih8eX1AhVR77sIHaheDiYQMygCegUIARDbAQ)Welcome to the BIMServer wiki!

# --->FULL GUIDE<---<br>How to create a BIMServer
1-Download the ECLIPSE idea from the link verifying that you correctly install all the following necessary plugins<br>
![](https://www.google.com/search?q=cielo&rlz=1C1GCEU_itIT944IT944&sxsrf=APq-WBukZNZtlL-E5UOkU24gF4SQ6ofW4A:1643972083599&source=lnms&tbm=isch&sa=X&ved=2ahUKEwjsxcCg8eX1AhWv8rsIHZUIAyYQ_AUoAXoECAIQAw&biw=1680&bih=907&dpr=1#imgrc=P-Vz8dueSS7fpM)<br>
2-Check that you have installed Maven otherwise follow the guide of the link<br>
https://maven.apache.org/guides/getting-started/windows-prerequisites.html<br>
3-After launching and setting the ide correctly, open the Perspective on the Window and select Other<br>
4-Select the Git perspective<br>
5-After opening the Git perspective, right click under Git Repositories and select Clone a Git Repository ...<br>
6-Insert the GiHub link of the BimServer code (https://github.com/opensourceBIM/BIMserver.git) and click Next<br>
7-Once in the Local Destination screen, check the (Import all existing projects…) option and press Finish<br>
8-After loading, the BimServer project will come out on the left and you will, then have to switch to Perspective Java to be able to view and modify it<br>
9-To run it the first time you will have to right click on BimServerJar in the left bar and press Run As and then set Java Application<br>
10-Then you will have to select “LocalDevBimServerStarter” which will be found in the “org.bimserver” package and if you want to give it more memory just add the command “-Xmx4g” in the VM arguments in the Arguments section.<br>
11-After pressing Run and starting the program, the eclipse console will open and compile the program. As soon as it has finished compiling, you can verify that it works correctly by going to your browser and in the address section type the following URL: http: // localhost : 8080. and you can find the interface at http: // localhost: 8080 / apps / console<br>
12-After stopping the run of the project on eclipse you will have to go to the BimServer folder<br>
13-Go to the folder path above<br>
14-Type CMD to open the command prompt<br>
15-The command prompt will open with already set the path on which you will have to work initially. Then type the command “mvn clean compile package -DskipTests”...Now you will have to wait a couple of minutes as there will be a build of the project.<br>
16-After the wait, you will have produced a .jar file in the BimServerJar target folder<br>
17-Double click on it and you will find the 2 jar files<br>
18-Now just go to the address bar of the folders at the top and type CMD as done previously.<br>
19-When you open the cmd you will already find yourself in the right path where you just need to type the following command "java -jar starter.jar" to start the server<br>
20-A short loading will then begin and the following screen will open...Clicking start starts the server<br>
21-When it tells you that the server has been created successfully, you can click Launch Webbrowser<br>
22-The BIMserver page will open on the browser where you can decide:<br>
-Click on BIM VIEWS, log in and then you can manage (add, view, delete) your IFC projects<br>
-Click on CONSOLE, log in at the top, and then you will have access to a "Service Interface" with various services that will allow you to manage (add, view, delete and much more) with an efficient and optimized interface.
