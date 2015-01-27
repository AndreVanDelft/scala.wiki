# SubScript Examples

Some SubScript example applications have been grouped in small Github repositiories:

* [Hello World](https://github.com/scala-subscript/helloworld-example.git) - to get started
* [Lookup Frame](https://github.com/scala-subscript/lookupframe-example.git) - as known from the presentations
* [Game of Life](https://github.com/scala-subscript/life-example.git) - larger GUI example
* [Ping Pong](https://github.com/scala-subscript/pingpong-example.git) - small actor example
* [AB](https://github.com/scala-subscript/ab-example.git) - small demos, especially for ACP students and researchers
* [Twitter Search](https://github.com/scala-subscript/subscript-twitter-search) - demonstration of the dataflow

# Building and Executing
The presented list has links to Github repositories. You can clone such example repositories to your own desktop in a local workspace folder, using standard Git commands. 

To see all examples available in a cloned repository, run `./gradlew list` from the root folder of that repository. 

To execute an example, run `./gradlew execute -Pexample=$name` where $name is any name from the `./gradlew list` command output.

For example, `./gradlew execute -Pexample=Bag_AB_loops` will run `Bag_AB_loops` example, provided it is contained in the `./gradlew list` output.