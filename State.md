Fragment state is a concept key to the declarative and seamlessly
reactive nature of Canvas. State represents an internal value used
by the Fragment in which it is declared.

A state variable represents one internal value in your fragment. It
is initialized with a default value, and then may be updated any
number of times after creation.

In addition, updating a state variable will rerender the fragment,
causing the UI to update. The following example shows how state can
be used to create a reactive UI. I suggest running the example and 
changing things to experiment with the system.

> Note that there is no explicit rerendering of the fragment, it is
  handled internally by Canvas.

```kotlin
val WithState = fragment(1, 1) {
    var number by useState(-1)

    println("WithState(number=$number)")
    val displayString = if (number == -1) "Click for number!" else "Number: $number"
    slot(0) {
        item(Material.ENDER_PEARL) {
            displayName(Component.text(displayString))
        }
        onClick {
            number = ThreadLocalRandom.current().nextInt()
        }
    }
}
```


### Rules
Any number of state elements may be created per Fragment, but there are a
few basic rules which must be followed.

1: State must be accessed in the same order every time the fragment is
   rendered. It may not be behind any branching logic. Some examples are
   below:
   ```kotlin
   // Valid
   val a by useState(0)
   val b by useState(0)

   // Any other logic
   ```
   ```kotlin
   // Invalid
   val a by useState(0)
   if (a > 5) {
       val b by useState(0)
   }

   // Any other logic
   ```
   ```kotlin
   // Invalid
   for (i in 1..10) {
       var num by useState(0)
       // ...
   }

   // Any other logic
   ```

2: State must be immutable. See [Internals](Internals#State) for an in
   depth explanation of why this restriction exists. I will not cover a
   full explanation of what immutable means, however, it is important to
   understand when using the state system. Some good resources are below:
  - [Mutability & Immutability](https://web.mit.edu/6.005/www/fa15/classes/09-immutability/)
  - [Immutable Objects in Java](https://www.baeldung.com/java-immutable-object)

   This restriction is not absolute, but the following exception is
   discouraged. You may put mutable accesses to state inside `mutable`
   blocks as shown in the example below.

```kotlin
val MyFragment = fragment {
    var myMutableState by useState(MyMutableClass())

    // Anywhere myMutableState is mutated
    mutate {
        // It is valid to do any mutation to
    }
}
```
   