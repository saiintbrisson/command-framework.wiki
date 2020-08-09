# Using command-framework as a dependency

[![](https://jitpack.io/v/SaiintBrisson/command-framework.svg)](https://jitpack.io/#SaiintBrisson/command-framework)

This project is hosted by [JitPack](https://jitpack.io/#SaiintBrisson/command-framework), build artifacts can be found on their site.

## Adding the repository

### Gradle

```groovy
repositories {
    maven {
        url 'https://jitpack.io'
    }
}
```

### Maven

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

## Bukkit

### Gradle

```groovy
dependencies {
    implementation 'com.github.SaiintBrisson.command-framework:bukkit:-SNAPSHOT'
}
```

### Maven

```xml
<dependencies>
    <dependency>
        <groupId>com.github.SaiintBrisson.command-framework</groupId>
        <artifactId>bukkit</artifactId>
        <version>-SNAPSHOT</version>
    </dependency>
</dependencies>
```

## BungeeCord

### Gradle

```groovy
dependencies {
    implementation 'com.github.SaiintBrisson.command-framework:bungee:-SNAPSHOT'
}
```

### Maven

```xml
<dependencies>
    <dependency>
        <groupId>com.github.SaiintBrisson.command-framework</groupId>
        <artifactId>bungee</artifactId>
        <version>-SNAPSHOT</version>
    </dependency>
</dependencies>
```

## Shared

### Gradle

```groovy
dependencies {
    implementation 'com.github.SaiintBrisson.command-framework:shared:-SNAPSHOT'
}
```

### Maven

```xml
<dependencies>
    <dependency>
        <groupId>com.github.SaiintBrisson.command-framework</groupId>
        <artifactId>shared</artifactId>
        <version>-SNAPSHOT</version>
    </dependency>
</dependencies>
```