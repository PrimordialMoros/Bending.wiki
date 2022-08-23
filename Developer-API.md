## Adding Bending to your project

The API artifact is published to the Maven Central repository:

[![Maven Central](https://img.shields.io/maven-central/v/me.moros/bending-api?label=bending%20api&style=flat-square)](https://search.maven.org/artifact/me.moros/bending-api)
#### Maven
```xml
 <dependency>
    <groupId>me.moros</groupId>
    <artifactId>bending-api</artifactId>
    <version>2.1.0</version>
    <scope>provided</scope>
</dependency>
 ```

#### Gradle (Kotlin)
```kotlin
repositories {
    mavenCentral()
}

dependencies {
    implementation("me.moros:bending-api:2.1.0")
}
```

### Using Snapshot Builds
To use snapshot builds, you will need to add the following repository:
#### Maven
```xml
<repositories>
    <repository>
        <id>sonatype-oss-snapshots1</id>
        <url>https://s01.oss.sonatype.org/content/repositories/snapshots/</url>
    </repository>
</repositories>
 ```

#### Gradle (Kotlin)
```kotlin
repositories {
    maven("https://s01.oss.sonatype.org/content/repositories/snapshots/")
}
```

## Obtaining an instance of the API:

The root API interface is Game.

You can obtain it using the Bukkit ServicesManager
```java
RegisteredServiceProvider<Game> provider = Bukkit.getServicesManager().getRegistration(Game.class);
if (provider != null) {
  Game game = provider.getProvider();
  // Do stuff with it
}
```

## Example Project

Take a look at this [example project](https://github.com/PrimordialMoros/bending-test-plugin) which adds a new ability. 
