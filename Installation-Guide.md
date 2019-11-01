# Socializer Installation Guide

Socializer downloads and extracts the events from the social networks and stores them in a central RDF repository provided by Halyard. The tool consists of a single JAR file (`socializer-1.0-jar-with-dependencies.jar`) that may be used locally or in the Hadoop cluster as described in the [[User guide|User-Guide]]. It expects the running HBase and Halyard installation in the target cluster.

## Halyard installation

[Halyard](https://merck.github.io/Halyard/) is a scalable repository that uses rdf4j and Apache HBase for data storage. The Halyard infrastructure must be installed according to the [installation manual](https://merck.github.io/Halyard/tools.html#installation). Socializer uses a direct access to the underlying HBase tables.

## Using the Pre-packaged Tool

The pre-packaged tool may be downloaded from [Releases](https://github.com/nesfit/socializer/releases).

## Building from sources

The package is built automatically using maven.

### Halyard Common dependency

The application requires `Halyard-Common` dependency, which is not in standard Maven repository. To install it into 
your local repo, run this command in application root folder.

```bash
mvn install:install-file -Dfile=libs/halyard-common-1.4-SNAPSHOT.jar -DgroupId=com.msd.gin.halyard.common -DartifactId=halyard-common -Dversion=1.4-SNAPSHOT -Dpackaging=jar -DgeneratePom=true
```

### Building the Package

Use the following command line to build the JAR package:

```bash
mvn clean compile assembly:single
```

The created JAR file will be found in the `target` folder.

## Acknowledgements

*This work was supported by the Ministry of the Interior of the Czech Republic as a part of the project Integrated platform for analysis of digital data from security incidents VI20172020062.*
