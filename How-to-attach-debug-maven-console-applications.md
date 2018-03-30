I will take maven quickstart project as example:

* step 1. create the simple-app project, open a terminal and type:
`mvn archetype:generate -DarchetypeGroupId=org.apache.maven.archetypes -DarchetypeArtifactId=maven-archetype-quickstart`
then input the groupId and artifactId:

![image](https://user-images.githubusercontent.com/17075863/38122142-ecfc0188-3405-11e8-9d47-901debaa35aa.png)

* step 2: open the generated folder `simple-app` in vscode, wait for the startup of java extensions:

![image](https://user-images.githubusercontent.com/17075863/38122245-6d51f3b0-3406-11e8-8f7e-4c816987993a.png)

* step 3: set a breakpoint at App.java and F5, choose `java`, a new folder named `.vscode` should be created

![image](https://user-images.githubusercontent.com/17075863/38122269-9a321e78-3406-11e8-9366-15494beec334.png)

* step 4: in terminal, goto the `simple-app` folder and type `mvn package` to build the maven project and then type `mvnDebug exec:java -Dexec.mainClass="com.ms.samples.App"` to start the mvn debug:
(be careful about the package name, it should be the groupId you have inputted in step 1)
![image](https://user-images.githubusercontent.com/17075863/38122318-dd978626-3406-11e8-996d-c8a170c80867.png)

* step 5: back to vscode, modify the launch.json inside the `.vscode` folder and change the port to `8000` (the default debug port in maven), switch to debug view, change the debug configuration to  "Debug (Attach)", and press F5 to start debug, wait some time and you will see the breakpoint is hit. 
```
{
    "type": "java",
    "name": "Debug (Attach)",
    "request": "attach",
    "hostName": "localhost",
    "port": 8000
}
```
![image](https://user-images.githubusercontent.com/17075863/38122424-7f50cffe-3407-11e8-830a-342b4538bf8e.png)

![image](https://user-images.githubusercontent.com/17075863/38122455-ad53b86c-3407-11e8-8ab8-70c2424ccf1c.png)

![image](https://user-images.githubusercontent.com/17075863/38122593-8ce6e198-3408-11e8-89b0-5e162605cb38.png)

