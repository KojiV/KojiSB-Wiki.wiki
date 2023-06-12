# Overview

To add the Java API to your plugin, import through either maven or gradle and then add "KojiSkyblock" to your dependencies part of your plugin.

# Adding the API

First, you have to add the JitPack repo to your file (assuming you don't already have it).

**For Maven:**
```xml
<repository>
  <id>jitpack.io</id>
  <url>https://jitpack.io</url>
</repository>
```

**For Gradle:**
```gradle
repositories {
  maven { url 'https://jitpack.io' }
}
```

Then add the actual dependency to the file. Note that this dependency uses the latest version of the plugin (1.2.9.1)

**For Maven:**
```xml
<dependency>
  <groupId>io.github.KojiV</groupId>
  <artifactId>KojiSkyblock</artifactId>
  <version>1.2.9.1</version>
  <scope>provided</scope>
</dependency>
```

**For Gradle:**
```gradle
dependencies {
  implementation("io.github.KojiV:KojiSkyblock:1.2.9.1") { isTransitive = false }
}
```