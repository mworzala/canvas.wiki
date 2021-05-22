Now that you have rendered your first fragment, it is imporant
to understand how to pass data between fragments.

Each fragment has some `data` associated with it in the form of
a Minestom `Data`.

TODO : This document is still a work in progress, but there is
an example below:

```kotlin
val WithData = fragment(1, 1) {
    val name: String = data.get("name") ?: "Canvas"

    item(0, Material.PAPER) {
        displayName(Component.text("Hello, $name"))
    }
}
```

We can use this component twice with different data options to see
the effect

```kotlin
val CompositionWithData = fragment(9, 1) {
    put(WithData, 0)
    put(WithData, 1) {
        set("name", "Michael")
    }
}
```

The result should look like: 

<p align="center">
  <img src="img/composition_with_data_0.png">
  <img src="img/composition_with_data_1.png">
</p>