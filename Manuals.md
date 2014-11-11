#Manuals
## Creating a new SubScript project
1. Create a new directory anywhere - it will be a root of the project (hereafter referred to as ```$PROOT```).
2. Initialize a new Scala project there. Invoke ```gradle init --type=scala-library``` from the ```$PROOT``` folder.
3. Turn the newly created Scala project into SubScript project. Open ```$PROOT/build.gradle``` and replace its contents with the [sample SubScript Gradle project file](https://gist.github.com/anatoliykmetyuk/e3a755c1eab248a39599).
4. Point your application's main class to Gradle. In the ```$PROOT/build.gradle```, locate the following line: ```mainClassName = 'MAIN CLASS MUST GO HERE'``` (line 12) and replace the ```MAIN CLASS MUST GO HERE``` with a fully qualified name of your project's main class.
5. Clear the ```$PROOT/src``` folder from the auto-generated sources. From the ```$PROOT```, execute: ```rm -v src/main/scala/*; rm -v src/test/scala/*```.
6. Under ```$PROOT/src/main/scala```, create all the sources of your project. Note, that if your project is a runnable application, its Main class should have a name defined by the ```mainClassName``` of the ```build.gradle``` script.
7. Use the commands defined in the [cheat sheet](https://github.com/AndreVanDelft/scala/wiki/SubScript-developer's-cheat-sheet) to work with this project.

## Testing a modified SubScript distribution
1. Build and push the distribution to the local Maven repository. Execute the ```gradle publish-local -Ddocs.skip=1``` command from the SubScript root folder.
2. Test the distribution against the OperatorsSuite tests case. Execute ```build/pack/bin/scala subscript.test.OperatorsSuiteApp```.
3. Test the distribution against your own code. Create a new SubScript project as defined in the previous section, write the test code there and check whether it behaves as expected.