# Troubleshooting
Project not loading and IntelliJ not loading: https://stackoverflow.com/questions/49235418/intellij-crashes-on-opening-gradle-project-why similar to my problem!

Prevent it from auto loading and crashing IDE: quickly cancel it. Then try this, https://stackoverflow.com/a/5362046


https://stackoverflow.com/questions/13578062/how-to-increase-ide-memory-limit-in-intellij-idea-on-mac/13581526#13581526

https://intellij-support.jetbrains.com/hc/en-us/articles/206544869-Configuring-JVM-options-and-platform-properties

https://stackoverflow.com/questions/4667483/how-is-the-default-java-heap-size-determined

https://stackoverflow.com/questions/14763079/what-are-the-xms-and-xmx-parameters-when-starting-jvms

https://www.jetbrains.com/help/idea/tuning-the-ide.html
![](https://imgur.com/sGmY58C.png)

![](https://imgur.com/kA5Jt1h.png)
Attempt to change to  "default gradle wrapper (recommended)"
![](https://imgur.com/OTeTiIa.png)
Still not working.

Downloaded and updated JDK https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html 

![](https://imgur.com/BVA9XyM.png)
Same error message after clicking ‘Import Gradle project’


**Two Part solution!**
1. Change the dropdown of ‘Gradle JVM’ to the most recent version ie.1.8.xx
2. https://stackoverflow.com/a/36616990 


![](https://imgur.com/OKsIBqq.png)
Finally, Lombok Requires Annotation Processing (resolved restart IDE)
