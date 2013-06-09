- [[Quick start|Installation#quick-start]]
- [[Import scaloid to your project|Installation#import-scaloid-to-your-project]]
- [[Build the source|Installation#build-the-source]]

## Quick start

### Starting a new project

**For maven:**

Fork [Hello world of Scaloid project](https://github.com/pocorall/hello-scaloid-maven).

**For sbt:**

Fork [Scaloid examples for sbt](https://github.com/placrosse/scaloid-examples)

### Add Scaloid into your existing project

Before start using Scaloid, *check your project is properly configured with Scala language*.

 1. [Import Scaloid to your project](#import-scaloid-to-your-project)
 1. Declare `import org.scaloid.common._` in your code.
 1. Modify the signature of your classes
  * If your class inherits `Activity`, change it to `SActivity`
  * If your class inherits `Service`, change it to `SService`
  * If your class (indirectly) inherits `Context`, add `trait SContext with LoggerTag`
  * Otherwise, setting an implicit value is required <br/>
    `implicit val ctx: Context = ...`

Then, you are ready to use Scaloid.

If you want to see how Scaloid can be used in action, check a [Scala port of apidemos app](https://github.com/pocorall/scaloid-apidemos).


## Import Scaloid to your project

Scaloid is released to the central maven repository.

For maven:

```xml
<dependency>
    <groupId>org.scaloid</groupId>
    <artifactId>scaloid</artifactId>
    <version>1.1_8_2.10</version>
</dependency>
```

For sbt:

```scala
libraryDependencies += "org.scaloid" % "scaloid" % "1.1_8_2.10"
```

##### Version number
Version number of Scaloid is consisted of three parts, separated by `_` characters. The first part is the version of Scaloid, the second is the level of Android API, and the last one is the version of Scala.

Please note that Android API provides backward compatibility. Therefore you can use a Scaloid artifact targeted to API level 8 for the Android application using the level 8 or *above*. In other side, Scala does not provide binary compatibility. The Scaloid artifact uploaded to the central repo is compiled with Scala 2.10. If you use other Scala versions, build the artifact as shown in the following subsection.


## Build the source

1. Clone the git repository
1. If needed, change version of Android API or Scala in pom.xml
1. Issue `mvn package`

 * Scaloid can be built with Android API level 8 or higher and Scala version 2.10.0 or higher.