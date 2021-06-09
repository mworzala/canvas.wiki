Now that you have rendered your first fragment, it is imporant
to understand how to pass data between fragments.

TODO : This document is still a work in progress, but there is
an example below:

```kotlin
fun WithData(name: String = "Canvas") = fragment(1, 1) {
    item(0, Material.PAPER) {
        displayName(Component.text("Hello, $name"))
    }
}
```

We can use this fragment twice with different data options to see
the effect

```kotlin
val CompositionWithData = fragment(9, 1) {
    put(WithData(), 0)
    put(WithData("Michael"), 1)
}
```

The result should look like: 

<p align="center">
  <img src="img/composition_with_data_0.png">
  <img src="img/composition_with_data_1.png">
</p>