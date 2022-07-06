## Adding Bending to your project
The API artifact is published to the Maven Central repository
#### Maven
```xml
 <dependency>
    <groupId>me.moros</groupId>
    <artifactId>bending-api</artifactId>
    <version>1.5.0</version>
    <scope>provided</scope>
</dependency>
 ```

#### Gradle (Kotlin)
```kotlin
repositories {
    mavenCentral()
}

dependencies {
    implementation("me.moros:bending-api:1.5.0")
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
