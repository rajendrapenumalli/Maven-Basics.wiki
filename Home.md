* Apache Maven is a software project management and comprehension tool.
* Convention over configuration
* Can be used to build and manage any Java-based project.
* Maven is a complete build life cycle framework.
* Maven artifacts
* Maven Repositories
  * Public Repositories
  * Private Enterprise Level Repositories 
  * Local Repositories/Cache (in <user_home>/.m2/repositories/)
* Installing maven
* Maven co-ordinates(GAV: group id,artifact name,version)

### Eclipse-Maven
   * Installing maven plugin from market store in eclipse
   * Creating Maven project in eclipse
### Maven From CLI
   * Creating Maven project in cmd
   * Then importing into eclipse
### POM file: Project Object Model
  * POM file structure
  * Super POM
  * Module/Child POM
  * Maven Co-ordinates (group-artifact-version)
  * Maven archetypes
  * [Maven Plugins](https://maven.apache.org/plugins/index.html)
  * Maven dependencies
  * Settings.xml file
  * Maven tasks and dependencies
* Maven uses a standard directory layout and a default build lifecycle.
#### Maven uses Convention over Configuration
* Assuming, ${basedir} denotes the project location −
```
Item	               Default
source code	        ${basedir}/src/main/java
Resources	        ${basedir}/src/main/resources
Tests	                ${basedir}/src/test
Complied byte code	${basedir}/target
distributable JAR	${basedir}/target/classes
```

### Maven Phases
* Following lifecycle phases (plus the other lifecycle phases not shown here) are executed sequentially to complete the default lifecycle
  *  **validate** - validate the project is correct and all necessary information is available
  *  **compile** - compile the source code of the project
  * **test** - test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed
  * **package** - take the compiled code and package it in its distributable format, such as a JAR,WAR,EAR,ZIP
  * **verify** - run any checks on results of integration tests to ensure quality criteria are met
  * **install** - install the package into the local repository, for use as a dependency in other projects locally
  * **deploy** - done in the build environment, copies the final package to the remote repository for sharing with other developers and projects.
### Maven helps to manage the following −
  *    Builds
  *    Documentation
  *    Reporting
  *    Dependencies
  *    SCMs
  *    Releases
  *    Distribution
  *    Mailing list


#### Mavenised Projects with
* log4j
* testng
* junit
* selenium
* restAssured

