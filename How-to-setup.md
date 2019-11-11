# Setup

1. Place this in your repository-section: 

```xml
<!-- TheWarKing Repo -->
<repository>
    <id>thewarking-public</id>
    <url>http://thewarking.de:8081/repository/PluginUtils/</url>
</repository>
```       


2. Place this in your dependency-section: 

```xml
<!-- StorageManager by Zeanon-->
<dependency>
<groupId>de.zeanon</groupId>
    <artifactId>storagemanager</artifactId>
    <version>1.1.9</version>
    <scope>compile</scope>
</dependency>
```       
    

3. Important! Use a shade plugin to make sure that the library is shaded into your final .jar file when your
plugin is compiled. 
The relocation is optional but heavily recommended.

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-shade-plugin</artifactId>
  <version>3.2.1</version>
  <executions>
    <execution>
      <phase>package</phase>
      <goals>
        <goal>shade</goal>
      </goals>
    </execution>
  </executions>
    <configuration>
    <relocations>
      <relocation>
        <pattern>de.zeanon</pattern>
        <shadedPattern>yourpackage.yourname.storage</shadedPattern>
      </relocation>
    </relocations>
    <createDependencyReducedPom>false</createDependencyReducedPom>
  </configuration>
</plugin>
```       
