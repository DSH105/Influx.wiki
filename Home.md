**WARNING: This wiki is still heavily under construction. If you wish to contribute, please make a [new issue](../issues/new)**

---

Welcome to **Influx** - the open source command management system, built to perform the heavy lifting behind **command syntax parsing** for you.

Influx is the continuation of **[CommandManager v2.0][cmd-manager]**. For more information on how to port your old command handlers over to Influx, see the page on **[[porting from CommandManager]]**

This wiki serves as the main source of documentation for **developers** learning, expanding on or contributing to the Influx project. Other important locations include:
* [Jenkins instance][ci] - Hosts automated builds of the Influx project
* [JavaDocs][jd] - API documentation

# ![nav][arrows-30] Quick Navigation

**It is highly recommended you begin your journey at the [Getting Started section](#getting-started)**.

|     [[About]]    |       [[API]]      |        [[Contributing]]       |
| ---------------- | ------------------ | ----------------------------- |
| ![help][help-80] |  ![code][code-80]  |      ![cubes][cubes-80]       |
| Learn about the Influx project | Read up on the official API documentation to learn how Influx works | Interested in improving an aspect of the project? Start here! |

# ![code][code-30] Getting Started

### Building

```
mvn clean install
```

Influx uses [Maven 3][mvn] to manage dependencies and project building. Simply run `mvn clean install` in the appropriate directory to build this project locally. A complete `.JAR` file will be generated in the `target/` directory for you to use.

### As a dependency

Influx can be added as a dependency by adding the following to your project's `pom.xml` file:

**Influx Maven repository:**

```xml

<repositories>

    <!-- All other dependencies -->

    <!-- Influx repo -->
    <repository>
        <id>dsh-repo</id>
        <url>http://repo.dsh105.com/</url>
    </repository>

</repositories>
```

**Influx as a depdenency:**
```xml
<dependencies>

    <!-- All other dependencies -->

    <!-- Influx -->
    <dependency>
        <groupId>com.dsh105</groupId>
        <artifactId>Influx</artifactId>
        <!-- LATEST can be replaced with the desired version -->
        <version>LATEST</version>
        <!-- Shading will be covered later -->
        <scope>compile</scope>
    </dependency>

</dependencies>
```

**It is also highly recommended** that Influx is **shaded** into your own project package. This can be accomplished using the Maven Shade plugin. The following is an **example** of how this can be achieved. [For more detailed information, visit the documentation for the shade plugin][shade-plugin].

```xml

<!-- ... -->

<build>

    <!-- ... -->

    <!-- Plugins -->
    <plugins>

        <!-- ... -->

        <!-- Shade -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>2.1</version>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                    <configuration>
                        <createDependencyReducedPom>false</createDependencyReducedPom>
                        <artifactSet>
                            <includes>
                                <include>com.dsh105:Commodus</include>
                            </includes>
                        </artifactSet>
                    </configuration>
                </execution>
            </executions>
        </plugin>

       <!-- ... -->

    </plugins>

    <!-- ... -->
</build>

<!-- ... -->
```

## ![talk][horn-30] Need to talk to a human?

[We'd love to talk to you](talk-to-us)

[cmd-manager]: https://github.com/DSH105/CommandManager/
[ci]: http://ci.dsh105.com/job/Influx
[jd]: http://jd.dsh105.com/Influx
[mvn]: http://maven.apache.org
[shade-plugin]: http://maven.apache.org/plugins/maven-shade-plugin/

[arrows-30]: https://assets.dsh105.com/wiki/influx/fa/black/arrows_30.png
[code-30]: https://assets.dsh105.com/wiki/influx/fa/black/code_30.png
[code-80]: https://assets.dsh105.com/wiki/influx/fa/black/code_80.png
[cubes-80]: https://assets.dsh105.com/wiki/influx/fa/black/cubes_80.png
[help-80]: https://assets.dsh105.com/wiki/influx/fa/black/question-circle_80.png
[horn-30]: https://assets.dsh105.com/wiki/influx/fa/black/bullhorn_30.png