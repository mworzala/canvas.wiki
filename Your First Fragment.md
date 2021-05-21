Canvas GUIs are created as a series of Fragments. A Fragment is simply
one or more slots, with a minimum size of 1x1 and a maximum size of 9x5.
A slot is the visual and functionality of a single inventory slot.

Everything is better with examples, so here is a very basic fragment:

> See [Naming Conventions](Naming-Conventions)

```kotlin
val AFragment = fragment(width = 9, height = 1) {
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
canvas.render(AFragment)
```

The result should look like the following:

<p align="center">
  <img src="img/first_fragment.png">
</p>

### Event listening

That is cool and all, what if you want to listen to a click on that item?
Simply attach a listener to the slot.

```kotlin
val FirstListener = fragment(9, 1) {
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
val Composition = fragment(9, 2) {
    put(FirstFragment, 0)
    put(FirstListener, 1 * width)
}
```

We are placing `FirstFragment` on the first line, and `FirstListener` on
the second line. Note that the component must fit where it is placed. It
should look like the following, and the bottom button should be clickable.

<p align="center">
  <img src="img/composition.png">
</p>

See [Fragment Data](Fragment-Data) for passing data between fragments.

See [State](State) for Fragment state.
