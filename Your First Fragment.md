Canvas GUIs are created as a series of Fragments. A Fragment is simply
one or more slots with items and/or state.

Everything is better with examples, so here is a very basic fragment:

```kotlin
val AFragment = fragment {
    item(0, Material.GLOWSTONE_DUST)
}
```

> See [Naming Conventions](Naming-Conventions) on why the title is capitalized.

