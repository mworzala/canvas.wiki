> This page is outdated (pre-1.0) and needs to be updated.

Canvas is at heart a Kotlin library. It makes heavy use of Kotlin DSLs,
which do not translate well to Java. Additionally, I have no intention
of adding Java interop for creating components. To make my point, here
is the `FirstFragment` from [Your First Fragment](Your-First-Fragment):

```java
Fragment FirstListener = FragmentKt.fragment(9, 1, new int[]{}, (context) -> {
    context.slot(0, (slot) -> {
        slot.item(Material.GLOWSTONE_DUST, (item) -> Unit.INSTANCE);
        slot.onClick((s, event) -> {
            System.out.println("Glowstone dust was clicked!");
            return Unit.INSTANCE;
        });
        return Unit.INSTANCE;
    });
    return Unit.INSTANCE;
});
```

Not fantastic right? No. That being said, it is possible to have a 
Kotlin source set in a java project. You can then put the Canvas
code in Kotlin while still using Java for the project overall. This
is the suggested approach for Java users.

Given that, lets see what it looks like to display the listener
fragment to a player in Java:

> A canvas may be reused after it is created.

```java
Player player; // = ...
Canvas canvas = CanvasProvider.canvas(player);
canvas.render(MyFragmentsKt.getFirstListener());
```

Well it's still not amazing. Lets do a little better with Kotlins
annotations. Firstly, that file name is rather annoying. This can 
be fixed with `@file:JvmName`:

```kotlin
// start of MyFragments.kt
@file:JvmName("MyFragments")

// ...
```

Next, a getter function for a constant value is an undesirable
effect. This can be solved with Kotlins `@JvmField` annotation.

```kotlin
@JvmField
val FirstListener = fragment { 
    // ...
}
```

Both of these combined, we can use the fragments from Java as if it
is defined in Java:

```java
Canvas canvas; // = ...
canvas.render(MyFragments.FirstListener)
```
