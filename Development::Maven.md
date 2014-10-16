# Developing with Maven #

  Maven is the most common project type for our projects. The directory layout looks like this:

     example/
     ├── pom.xml
     ├── README.md
     ├── settings.xml
     └── example-module
         ├── pom.xml
         ├── README.md
         └── src
             ├── main
             │   └── java
             │       └── com
             │           └── argyledata
             │               └── example
             │                   └── Example.java
             └── test
                 └── java
                     └── com
                         └── argyledata
                             └── example
                                 └── ExampleTest.java

### The Parent POM File ###

    <project>
      <modelVersion>4.0.0</modelVersion>
      <groupId>com.argyledata.example</groupId>
      <artifactId>example-parent</artifactId>
      <version>1.0.0-SNAPSHOT</version>
      <packaging>pom</packaging>
      <modules>
        <module>example-module</module>
      </modules>
    
      <distributionManagement>
        <repository>
          <id>argyledata-releases</id>
          <name>argyledata-releases</name>
          <url>http://argyledata.artifactoryonline.com/argyledata/libs-releases-local</url>
        </repository>
        <snapshotRepository>
          <id>argyledata-snapshots</id>
          <name>argyledata-snapshots</name>
          <url>http://argyledata.artifactoryonline.com/argyledata/libs-snapshots-local</url>
        </snapshotRepository>
      </distributionManagement>
    </project>


### The Module POM File ###

    <project>
    
      <properties>
        <!-- default properties should be put here -->
        <example.version>1.0.0-SNAPSHOT</example.version>
      </properties>
      
      <profiles>
    <!-- profiles should be put here and 
         override default properties and/or add dependencies -->
      </profiles>
    
      <parent>
        <groupId>com.argyle.accumulo.plugins</groupId>
        <artifactId>accumulo-plugins</artifactId>
        <version>${example.version}</version>
        <relativePath>../</relativePath>
      </parent>
    
      <modelVersion>4.0.0</modelVersion>
      <groupId>com.argyle.accumulo.plugins</groupId>
      <artifactId>example-module</artifactId>
      <name>Example Module</name>
      <description>An Example Module for a Project</description>
    
      <dependencies>
      <!-- put dependencies here -->
      </dependencies>
    </project>

### Settings File ###

    <settings>
      <servers>
        <server>
          <username>mvnuser</username>
          <password><!-- get encrypted password --></password>
          <id>central</id>
        </server>
        <server>
          <username>mvnuser</username>
          <password><!-- get encrypted password --></password>
          <id>argyledata-snapshots</id>
        </server>
        <server>
          <username>mvnuser</username>
          <password><!-- get encrypted password --></password>
          <id>argyledata-releases</id>
        </server>
      </servers>
      <profiles>
        <profile>
          <repositories>
            <repository>
              <snapshots/>
              <id>argyledata-snapshots</id>
              <name>snapshots</name>
              <url>http://argyledata.artifactoryonline.com/argyledata/libs-snapshots-local</url>
            </repository>
            <repository>
              <releases/>
              <id>argyledata-releases</id>
              <name>releases</name>
              <url>http://argyledata.artifactoryonline.com/argyledata/libs-releases-local</url>
            </repository>
          </repositories>
          <pluginRepositories>
            <pluginRepository>
               <snapshots>
                 <enabled>false</enabled>
               </snapshots>
               <id>central</id>
               <name>plugins-releases</name>
               <url>http://argyledata.artifactoryonline.com/argyledata/plugins-releases</url>
             </pluginRepository>
             <pluginRepository>
               <snapshots />
               <id>snapshots</id>
               <name>plugins-snapshots</name>
               <url>http://argyledata.artifactoryonline.com/argyledata/plugins-snapshots</url>
             </pluginRepository>
          </pluginRepositories>
          <id>artifactory</id>
        </profile>
      </profiles>
      <activeProfiles>
        <activeProfile>artifactory</activeProfile>
      </activeProfiles>
    </settings>

## Version Control ##
  Maven does not actually provide version control, however it does attach a "version string" that should be inserted or changed according to the particular build. This can be done by creating profiles to override the default properties.

    ...
    <properties>
      <example.version>1.0.0-SNAPSHOT</example.version>
    </properties>
    ...
    <profiles>
      <id>distribution</id>
      <activation>
        <property>
          <name>env</name>
          <value>dist</value>
        </property>
      <activation>
      <properties>
        <example.version>1.0.0</example.version>
      </properties>
    </profiles>
    ....

  The downside to doing the versions this way, is that every time we need to increment the version, the developer needs to visit each pom and change the version number. I did experiment with placing the variables in the settings.xml, however it made the pom invalid in the jar and the pom file was useless without the settings.xml file.

## Building ##

  Building with maven is pretty straight forward:

    # Directory example/  (or the root of the project)
    mvn install

Will cause maven to build all our code in all our modules and, test them, and install the resulting jar files into your local repository to be called by other projects.

    # Directory example/  (or the root of the project)
    mvn clean install

Will cause maven to first clean up the old build files, then perform the same goals as stated above.

    # Directory example/  (or the root of the project)
    mvn install -Dmaven.test.skip

Will cause maven to perform the install goals, but skip testings. This is useful for when you want to quickly test a change you made without waiting for the tests to complete.

    # Directory example/  (or the root of the project)
    mvn install --settings ./settings.xml

You can perform all the same steps as above in a module's folder to build a single module, however use the `--settings ../settings.xml` to point to the `settings.xml` file. 

## Testing ##

maven executes all the junit tests in `example/example-module/src/test/java` every time when the developer invokes `install`, `test`, or `deploy` goals unless the environment variable `-Dmaven.test.skip` was specified in the call.

## Deployment ##
  The settings pom contains information on our repository for our maven deployments. The Parent pom.xml file contains the `<distributionManagement>` tag which defines where to push the resulting jars. The repositories are also listed in the settings which tells the build where it can find other dependencies.