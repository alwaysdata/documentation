---
title: Configure Java
eleventyNavigation:
  key: Configure Java
  parent: Java
---

## Supported versions

| |
| --- |
| 25 |
| 21 |
| 17 |
| 11 |
| 8 |

You can change the default version in the administration interface, in **Environment > Java**. For example, this
version runs when you start `java`.

Versions aren't necessarily [already installed](/en/docs/web-hosting/languages/#versions).

> [!NOTE]
> Only **[LTS versions](https://www.java.com/releases/)** are available.

## Binary to use

To use a version of Java other than the default one, do one of the following:

- Go to **Environment > Java**.
- Use `JAVA_VERSION=[VERSION] java`, and replace `[VERSION]` with the Java version that you want.

## Environment

Your Java environment starts empty, with no preinstalled libraries.

## HTTP deployment

To deploy an HTTP application with Java, create a site in **Web > Sites**. You can use two site types.

### Java

This type uses the [Apache Tomcat](https://tomcat.apache.org/) HTTP server.

![](images/java-tomcat.png)

- Type: choose *Java*
- Application path: the path of your Java application file

You can also fill in the following optional fields:

- Environment variables to set
- A specific Java version to use

### User program

[Overview](/en/docs/web-hosting/sites/http-servers/user-program/)

![](images/user-program.png)

Specify the command that starts your Java application—for example[^1]:

- [Jenkins](https://www.jenkins.io/doc/book/installing/initial-settings/)

```sh
java -Xmx512m -jar jenkins.war --httpListenAddress=$IP --httpPort=$PORT
```

- [Spring](https://docs.spring.io/spring-boot/docs/current/reference/html/application-properties.html#appendix.application-properties.server)

```sh
java -jar app.jar --server.address=:: --server.port=$PORT
```

> [!WARNING] Warning
> Your application must listen on IP address `::` and the port shown under the *Command* field of the site
> configuration, or use the IP and PORT environment variables.

[^1]: Options depend on the application. If you need to set the IP address and the port in the command, then **always** check the documentation of the application to find the options to use. These options can also be in a configuration file.
