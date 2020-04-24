We use [MapgieBridge](https://github.com/MagpieBridge/MagpieBridge) as example:

1. [Here](https://github.com/MagpieBridge/MagpieBridge/packages/62902) you can find all MagpieBridge github packages, add one version as dependency to your `pom.xml` file
~~~xml
<dependencies>
  <dependency>
    <groupId>magpiebridge</groupId>
    <artifactId>magpiebridge</artifactId>
    <version>0.0.6</version>
  </dependency>
</dependencies>
~~~
2. Add the github repository to your `pom.xml` file. This tells maven where to find the MagpieBridge dependency. 
~~~xml
<repositories>
  <repository>
    <id>github</id>
    <name>GitHub MagpieBridge Apache Maven Packages</name>
    <url>https://maven.pkg.github.com/MagpieBridge/MagpieBridge</url>
  </repository>
</repositories>
~~~

3. Configure authentication for github in your [`settings.xml`](https://maven.apache.org/settings.html) for maven by adding the following lines.

~~~xml
<servers>
  <server>
  <id>github</id>
  <username>YOUR GITHUB USERNAME</username>
  <password>YOUR GITHUB PERSONAL ACCESS TOKEN</password>
  </server>
</servers>
~~~ 
Your personal access token can be created on your GitHub `Settings/Developer settings` page or [via command line](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line).
Select the scopes `repo, read:packages` when creating your personal access token. 
 