Canvas GUIs are created as a series of Fragments. A Fragment is simply
one or more slots with items and/or state.

Everything is better with examples, so here is a very basic fragment:

> See [Naming Conventions](Naming-Conventions) on why the title is capitalized.

```kotlin
val AFragment = fragment {
    item(0, Material.GLOWSTONE_DUST)
}
```

This basic example will only add a glowstone dust in slot 0, but we
can see the result by rendering it in a player inventory as so:

```kotlin
val player: Player // = ...
```

<div style="display: flex; justify-content: space-between;">
<div style="width: 48%">

```kotlin
// kotlin code 
```

</div>
<div style="width: 48%">

```java
// Java code
```

</div>
</div>

