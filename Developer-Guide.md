IntelliJ IDEA instructions:
1) Clone the repository to the folder of your choosing.
2) Edit gradle.properties and change org.gradle.java.home to your java jdk path.
3) Open IntelliJ and select import project.
4) Select the TopDown folder that you cloned.
5) Import project from external module with gradle.
6) Use auto-import, customizable gradle wrapper, and set the gradle JVM to use JAVA_HOME.
7) Click finish and wait for project to import.
8) Once the project is open, open the gradle project view and run root/tasks/build/build to build the project.
9) Run desktop/tasks/other/run to run the project.

steps 8 and 9 can be done from the command line as well.
once navigated to the correct module in the command line use the command "gradlew build" to build or "gradlew run" to run.
