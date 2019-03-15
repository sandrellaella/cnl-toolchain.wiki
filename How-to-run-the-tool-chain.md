# Installing Stardog Knowledge Graph

https://www.stardog.com/
- you need a licence
- request a 60-day trial enterprise version (unlimited size of knowledge base; community version only allows a limited size of triples)
- start stardog server

> stardog-admin server start

# Running the Example Project
The CNL toolchain project contains one class CNLToolchain.java with a main method that combines all the components of the toolchain. Currently, the prototype can be started either from 1) the Eclipse IDE or 2) the command line interface. For the second option, you can download the jar archive with all dependencies included from: **TODO**
For the future, it is planned to provide support for continous validation, e.g., by integrating the approach into the build process (e.g. maven) or into a continuous integration server (e.g. Jenkins). 

In order to demonstrate the approach, an example project (simple-example-project) is provided. 
The project defines two architectural rules. The rules are based on a project called TEAMMATES, see https://github.com/TEAMMATES/teammates. In this project, the two architecture concepts - amongst others - are defined: LogicType and DBType. A LogicType is responsible for business logic, whereas a DBType handles the communication with the Database. For the two concepts, the following rules apply:

> Every LogicType must use a DBType.

and

> No DBType can use a LogicType.

These two rules are documented in the architecture.adoc file stored in the example project. This is an asciidoc-based arc42 template. 
The project contains only two Java files: PersonLogic and PersonDB. PersonLogic implements the LogicType concept and PersonDB implements the DBType concept. Both Java classes contain a violation. In the following, the CNL toolchain is applied on the project in order to detect the violations.

## Initializing

- clone the example project
- specify path to architecture document
- specify path to source code
- specify server address; at the moment, a local instance of the stardog server is assumed
- specify the database in which the results should be stored
- if database does not exist yet, a new one is created
- context: defines the named graph where the results are stored in the Stardog knowledge base

## Executing 
- executing...

## Showing the results of the verification
- get the results from the database by SPARQL queries