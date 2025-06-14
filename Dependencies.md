### Gradle Setup (Kotlin DSL)
```kotlin
repositories {
    mavenCentral()
    maven { url = uri("https://jitpack.io") }
}

dependencies {
    compileOnly("com.github.EasyCloudService.cloud:easycloud-api:[current_version]")
    compileOnly("com.github.EasyCloudService.cloud:easycloud-service:[current_version]")
}
```

### Maven Setup
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
<dependency>
    <groupId>com.github.EasyCloudService.cloud</groupId>
    <artifactId>easycloud-api</artifactId>
    <version>[current_version]</version>
    <scope>provided</scope>
</dependency>
<dependency>
    <groupId>com.github.EasyCloudService.cloud</groupId>
    <artifactId>easycloud-service</artifactId>
    <version>[current_version]</version>
    <scope>provided</scope>
    <exclusions>
        <exclusion>
            <groupId>io.activej</groupId>
            <artifactId>activej</artifactId>
        </exclusion>
    </exclusions>
</dependency>
</dependencies>
```