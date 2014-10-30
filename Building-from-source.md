# Building the tools

PET is build using Apache MAVEN, that will handle all the necessary dependencies for its execution. 

An alternative option is that of using the Eclipse platform, that has been used for PET development; Eclipse will handle the build process and allow faster development. For instructions see: [Working with Eclipse](https://github.com/pericles-project/pet/wiki/Eclipse-installation)

In order to build PET, first install maven. There are various option, the most general being described here: 
[How to get maven running](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)

Once MAVEN is installed:

1 - go to the "external_tool/OfficeDDT" folder

(_Office DDT is an external dependency for a PET module, and must be installed separately as it's not available on official repositories; there is also some issue with missing files on some tests, hence the option_)

2 - run mvn install -DskipTests

3 - go back to the PET folder

4 - run mvn package -DskipTests

5 - a distribution version of PET will be built and can be found in the target folder 'target': "PET-extractor-1.0-SNAPSHOT.zip"

