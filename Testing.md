The Dashboard uses two testing suites:

* [JUNIT](http://junit.org/junit4/)
* [Arquillian](http://arquillian.org/)

JUNIT will work out of the bag as it already has its dependency set in the pom.xml however Arquillian requires a bit more of a setup.

# Arquillian

## Requirements

* Glassfish 4.0 installed and running on your local machine.
* An empty database connected to the Glassfish with a persistence unit name of dashboard.

## How to run

To run the test you must use the glassfish-remote-3.1 profile:
* ``` mvn test -Pglassfish-remote-3.1 ```

