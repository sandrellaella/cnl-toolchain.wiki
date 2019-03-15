# Installing Stardog Knowledge Graph

https://www.stardog.com/
- you need a licence
- request a 60-day trial enterprise version (unlimited size of knowledge base; community version only allows a limited size of triples)
- start stardog server

> stardog-admin server start

# Running the Example Project
- CNL toolchain project contains one class with a main method
- main method can be started from an IDE
- or the compiled class can be invoked from the command line interface
- in the future it is planned to provide support for continous validation, e.g., by integrating the approach into the build process (e.g. maven) or into a continuous integration server (e.g. Jenkins)
- example project is based on architectural rules as defined in the TEAMMATES project, see https://github.com/TEAMMATES/teammates
- two rules are defined
- a very simple source code is provided
- two java classes; PersonLogic and PersonDB; each representing an implementation of an architecture concept; PersonLogic is a Logic Type; PersonDB is a DBType
- the source code violates the two rules
- PersonLogic does not use any DBType; PersonDB uses PersonLogic
- specify path to architecture document
- specify path to source code
- specify server address; at the moment, a local instance of the stardog server is assumed
- specify the database in which the results should be stored
- if database does not exist yet, a new one is created
- context: defines the named graph where the results are stored in the Stardog knowledge base
- executing...
- get the results from the database by SPARQL queries