To start, you will need to add canvas to your build script,
there is an example for Gradle found below. If you use maven,
the process should be similar.

Canvas is hosted on Maven Central. The latest version can be
found by checking the [Releases](https://github.com/mworzala/canvas/releases) tab on GitHub.

> You will also need Kotlin to use Canvas. Instructions can 
  be found [here](https://kotlinlang.org/docs/gradle.html).

```groovy
repositories {
    mavenCentral()
    // ...
}

dependencies {
    implementation("com.mattworzala:canvas:VERSION")
}
```

See [Your First Fragment](Your-First-Fragment) for a basic
introduction to Canvas.
