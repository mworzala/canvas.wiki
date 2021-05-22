To start, you will need to add canvas to your build script,
there is an example for Gradle found below. If you use maven,
the process should be similar.

Canvas is currently hosted on Jitpack, however, it will most
likely be moving to Maven Central soon. The latest `TAG` can
be found [here](https://jitpack.io/#mworzala/canvas).

> You will also need Kotlin to use Canvas. Instructions can 
  be found [here](https://kotlinlang.org/docs/gradle.html).

```groovy
repositories {
    // ...
    maven(url = "https://jitpack.io")
}

dependencies {
    implementation("com.github.mworzala:canvas:TAG")
}
```

See [Your First Fragment](Your-First-Fragment) for a basic
introduction to Canvas.
