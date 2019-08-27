### Maven Installation

#### Prerequisites:
* Ensure JAVA_HOME environment variable is set and points to your JDK installation
  * **On linux:**
     * Check environment variable : $ echo $JAVA_HOME
  * **On Windows:**
     * Check environment variable : echo %JAVA_HOME% 

#### Procedure:
1. Unzip Maven binary
  **_$ unzip apache-maven-3.6.1-bin.zip_**
1. Unzip Maven binary and Add the bin directory of the created directory apache-maven-3.6.1 to the PATH environment variable
  **_$ export PATH=/opt/apache-maven-3.6.1/bin:$PATH_**
1. Confirm with mvn -v in a new shell. 
  _**$ mvn -v**_