Canvas GUIs are created as a series of Fragments. A Fragment is simply
one or more slots, with a minimum size of 1x1 and a maximum size of 9x5.
A slot is the visual and functionality of a single inventory slot.

Everything is better with examples, so here is a very basic fragment:

> See [Naming Conventions](Naming-Conventions)

```kotlin
fun AFragment() = fragment(width = 9, height = 1) {
    item(0, Material.GLOWSTONE_DUST)
}
```

This basic example will only add a glowstone dust in slot 0, but we
can see the result by rendering it in a player inventory as so:

```kotlin
//
val player: Player // = ...
val canvas = player.canvas

// Draw the fragment
canvas.render(FirstFragment::AFragment)
```

The result should look like the following:

<p align="center">
  <img src="img/first_fragment.png">
</p>

### Event listening

That is cool and all, what if you want to listen to a click on that item?
Simply attach a listener to the slot.

```kotlin
fun FirstListener() = fragment(9, 1) {
    slot(0) {
        item(Material.GLOWSTONE_DUST)
        onClick {
            println("Glowstone dust was clicked!")
        }
    }
}
```

If you open that fragment for the player it should look the same visually,
however, if you click the glowstone this time there should be a message
in the server console.

See [Slot Events](Slot-Events) for more info.

### Composition

Using a single object for the entire GUI is fine, however, you miss out
on the reusability which comes from a component system. As a bonus, using
fragments within others is super simple!

```kotlin
fun Composition() = fragment(9, 2) {
    put(FirstFragment(), 0)
    put(FirstListener(), 1 * width)
}
```

We are placing `FirstFragment` on the first line, and `FirstListener` on
the second line. Note that the component must fit where it is placed. It
should look like the following, and the bottom button should be clickable.

<p align="center">
  <img src="img/composition.png">
</p>

### Inventory Metadata
Before moving on, you may have noticed that the inventory is always named
"Unnamed Canvas" in these examples. This is the default name for canvas
inventories and must be set by a fragment. It may be set by any fragment,
but it is common to set it in the root if the name is static. We can 
modify the very first example to set the inventory name.

> Note that the title property of the inventory is an Adventure Component.
  The field `sTitle` may also be used for a `String` variant.

```kotlin
fun TitledFragment() = fragment(width = 9, height = 1) {
    inventory.title = Component.text("Titled Inventory")

    item(0, Material.GLOWSTONE_DUST)
}
```

If we render this now, it will show the title:

<p align="center">
  <img src="img/titled_fragment.png">
</p>

See [Passing Data](Passing-Data) for passing data between fragments.

See [State](State) for Fragment state.
