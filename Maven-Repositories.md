
### Maven Local Repo
   *  Local Repository (.m2 folder)
   *  Remote Repository
      * ­default is central(https://repo.maven.apache.org/maven2/)
      * override default (or) add addl repo’s (third­party/company­internal)

Maven searches for the dependencies in the following order:

First looks into  Local repository if not then then looks into  Central repository if not then looks into Remote repository.

![mavenrepository](https://github.com/rajendrapenumalli/Maven-Basics/blob/master/mavenrepository.jpg)

#### Local Repository

    * Unix/Mac OS X :  ~/.m2/repository
    * Windows : C:\Users\{your-username}\.m2\repository
