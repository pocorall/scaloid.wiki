- [[Quick start|Installation#quick-start]]
- [[Add Scaloid dependency to your project|Installation#add-scaloid-dependency-to-your-project]]

## Quick start

### Starting a new project

Fork one of this to start a new project:

 * [Hello world of Scaloid for sbt](https://github.com/pocorall/hello-scaloid-sbt) (recommended)
 * [Hello world of Scaloid for maven](https://github.com/pocorall/hello-scaloid-maven)
 * [Hello world of Scaloid for gradle](https://github.com/pocorall/hello-scaloid-gradle)

### Adopting Scaloid for your existing project

Before start using Scaloid, *check your project is properly configured with Scala language*.
After it is done, you can add Scaloid as follows:

 1. [Add Scaloid dependency to your project](#add-scaloid-dependency-to-your-project)
 1. Declare `import org.scaloid.common._` in your code.
 1. Modify the signature of your classes
  * If your class inherits `Activity`, change it to `SActivity`
  * If your class inherits `Service`, change it to `SService`
  * If your class (indirectly) inherits `Context`, add `trait SContext with LoggerTag`
  * Otherwise, setting an implicit value is required <br/>
    `implicit val ctx: Context = ...`

Then, you are ready to use Scaloid.

## Troubleshooting

#### java.lang.IllegalArgumentException: method ID not in [0, 0xffff]: 65536
Proguard is not properly setup. Please refer a configuration file from [official template project for sbt](https://github.com/pocorall/hello-scaloid-sbt) and [maven](https://github.com/pocorall/hello-scaloid-maven).

## Add Scaloid dependency to your project

Scaloid is released to the central maven repository.

For maven:

```xml
<dependency>
    <groupId>org.scaloid</groupId>
    <artifactId>scaloid_2.11</artifactId>
    <version>3.6.1-10</version>
</dependency>
```

For sbt:

```scala
libraryDependencies += "org.scaloid" %% "scaloid" % "3.6.1-10"
```

For Android Studio using gradle:

Add this line to your `build.gradle` file:

```
compile 'org.scaloid:scaloid_2.11:3.6.1-10+'
```

##### Version number
Version number of Scaloid is consisted of two parts, separated by a `-` character. The first part is the version of Scaloid, the second is the level of Android API.

Please note that Android API provides backward compatibility. Therefore you can use a Scaloid artifact targeted to API level 10 for the Android application using the level 10 or *above*. In other side, Scala does not provide binary compatibility. The Scaloid artifact uploaded to the central repo is compiled with Scala 2.11. If you use other Scala versions, build the artifact as shown in the following subsection.


<hr/>
* See also: [[Building Scaloid|Inside-Scaloid#building-scaloid]]