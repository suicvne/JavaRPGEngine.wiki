# Preliminary

The move to LibGDX was one that, while coupled with a few disadvantages due to the gradle requirement, ultimately made it worth it to move over. I'm building a 2D RPG, I don't need raw OpenGL calls and I don't need to fiddle with float values and rewrite my entire drawing code to get a camera to work. Nope, I got it working in about 20 minutes with LibGDX.

# Plugins
**NOTE**: all the screenshots are taken under my OS X virtual machine. The performance sucks but I was at least able to confirm it works!

In order to import and use this project, you will need the free plugin "eclipse-gradle-integration". 

1. Navigate to the project's [GitHub page](https://github.com/spring-projects/eclipse-integration-gradle). In the README.md, you will find links to the Eclipse plugin sites. Copy the stable one to your clipboard.
![](http://mrmiketheripper.x10.mx/rpg/instructions/1.png)

2. Select "Help>Install New Software" in Eclipse as shown.
![](http://mrmiketheripper.x10.mx/rpg/instructions/2.png)

3. Paste in the URL you copied earlier and hit enter. Select all, hit next and let the installer run. Accept any agreements.
![](http://mrmiketheripper.x10.mx/rpg/instructions/3.png)

4. Restart Eclipse as prompted. Assuming you've already forked the repository, right click project explorer>Import.
![](http://mrmiketheripper.x10.mx/rpg/instructions/4.png)

5. Select the new "Gradle Project" option from the list shown.
![](http://mrmiketheripper.x10.mx/rpg/instructions/5.png)

6. Select the directory that contains the folders such as "core" and "desktop". Do *NOT* select any of the folders inside of there.
![](http://mrmiketheripper.x10.mx/rpg/instructions/6.png)

7. Just click the buttons as numbered.
![](http://mrmiketheripper.x10.mx/rpg/instructions/7.png)

8. Presto! The project should be imported after you hit next and all that. Here is the new Run Configuration you need to use to launch the game.
![](http://mrmiketheripper.x10.mx/rpg/instructions/8.png)