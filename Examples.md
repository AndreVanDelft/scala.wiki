# List of examples
* [AB](https://github.com/scala-subscript/ab-example.git)
* [Hello World](https://github.com/scala-subscript/helloworld-example.git)
* [Lookup Frame](https://github.com/scala-subscript/lookupframe-example.git)
* [Ping Pong](https://github.com/scala-subscript/pingpong-example.git)
* [Game of Life](https://github.com/scala-subscript/life-example.git)

# Running the examples
In order to see all examples available in a cloned repository, run `./gradlew list` from the root folder of this repository. In order to run an example, run `./gradlew execute -Pexample=$name` where $name is any name from the `./gradlew list` command output.

For example, `./gradlew execute -Pexample=Bag_AB_loops` will run `Bag_AB_loops` example, provided it is contained in the `./gradlew list` output.