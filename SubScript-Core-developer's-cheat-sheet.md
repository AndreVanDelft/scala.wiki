# Commands
## SubScript distribution
These commands are used when working with **SubScript distribution** and are called from the **SubScript root folder**.

| Operation     | Command       |Description|
|---------------|---------------|-----------|
|Build SubScript|```gradle build```|Builds SubScript without publishing.|
|Publish to local Maven repository|```gradle publish-local -Ddocs.skip=1```|Builds SubScript and publishes it to the local Maven repository. ```-Ddocs.skip=1``` tells Ant to skip documentation generation, which may be time-consuming.|
|Run OperatorsSuite test|```build/pack/bin/scala subscript.test.OperatorsSuiteApp```|Tests SubScript operators. ```-v``` at the end will produce verbose output.|

## SubScript-based project
These commands are used when working with **projects that use SubScript** and are called from the **target project's folder**.

|Operation|Command|Description|
|---------|-------|-----------|
|Build|```gradle build```|Builds the project - compiles it and then creates a jar-file with the bytecode.|
|Run|```gradle run```|Runs the project.|
|Debug|```gradle debug```|Launches SubScript Debugger to debug the project.|
|View AST|```$SUBSCRIPT_HOME/build/pack/bin/scalac -Ybrowse:$PHASE $SOURCE_FILE```|<ul><li>```$SUBSCRIPT_HOME``` - a path to the SubScript root folder. ```$SUBSCRIPT_HOME/build/pack/bin/scalac``` will point to the SubScript Scala compiler executable when ```$SUBSCRIPT_HOME``` is set correctly.</li><li>```$PHASE``` - the compiler phase after which the AST will be displayed (e.g. ```1``` or ```parser```). The names of the phases can be found in the [compiler documentation](http://www.scala-lang.org/old/sites/default/files/linuxsoft_archives/docu/files/tools/scalac.html).</li><li>$SOURCE_FILE</li> - a path to the source file to be examined.</ul>Note that if the source file depends on a third-party bytecode (one that doesn't belong to Scala or SubScript distributions), it should be included using the ```-classpath``` flag as defined by the [compiler documentation](http://www.scala-lang.org/old/sites/default/files/linuxsoft_archives/docu/files/tools/scalac.html).|

# Manuals
## Modifying and testing SubScript distribution

1. Build and push the distribution to the local Maven repository. Execute the ```gradle publish-local -Ddocs.skip=1``` command from the SubScript root folder.
2. Create a new SubScript-based project that will be used for testing purposes.
    1. Create a new directory anywhere - it will be a root of the testing project (hereafter referred to as ```$PROOT```).
    2. Initialize a new Scala project there. Invoke ```gradle init --type=scala-library``` from the ```$PROOT``` folder.
    3. Turn the newly created Scala project into SubScript project. Open ```$PROOT/build.gradle``` and replace its contents with the [sample SubScript Gradle project file](https://gist.github.com/anatoliykmetyuk/e3a755c1eab248a39599). Then, locate the following line: ```mainClassName = 'MAIN CLASS MUST GO HERE'``` (line 12) in this file, and replace the ```MAIN CLASS MUST GO HERE``` words with a fully qualified name of your project's main class.
3. Clear the ```$PROOT/src``` folder from the auto-generated sources. From the ```$PROOT```, execute: ```rm -v src/main/scala/*; rm -v src/test/scala/*```.
4. Under ```$PROOT/src/main/scala``` create all the sources of your project. Note, that if your project is a runnable application, its Main class should have a name defined by the ```mainClassName``` of the ```build.gradle``` script.
5. Use the commands defined in the "Commands"/"SubScript-based project" to work with this project.