TODO

## State
The state system is built on the back of Kotlin 
[Property Delegates](https://kotlinlang.org/docs/delegated-properties.html)
so understanding them is key to understanding the state backend. This is
used to rerender the UI whenever the value is updated, and the reason behind
the two restrictions discussed in [Getting Started/State](State).

Consider the following example:

```kotlin
class MyMutableClass {
    var a: Int = 0
    private var b: Int = 0

    fun setBToSquare(num: Int) {
        b = num * num
    }
}

val MyFragment = fragment {
    var myClass by useState(MyMutableClass())

    println("myClass($myClass)")
    slot(0) {
        item(Material.PAPER)
        onClick {
            myClass.a = 5
            myClass.b = 2
        }
    }
}
```

The value of `myClass` is defined as the default and it stays the same
instance throughout, which means that the state setter is never called.
The result of this is that the fragment will not be rerendered when
`myClass` is modified. Indeed, if you run this example, clicking the
button will not cause the print to be executed.

Using immutable state is not always a simple option, so there needed to
be a workaround. The core issue here is that rerendering is not happening
when state is mutated, so the `mutate` block was introduced. Any mutable
state variable may only be modified inside a `mutate` block, which will
handle appropriate rerendering of the UI. An updated version of the above
example can be found below:

```kotlin
val MyFragment = fragment {
    var myClass by useState(MyMutableClass())

    println("myClass($myClass)")
    slot(0) {
        item(Material.PAPER)
        onClick {
            mutate {
                myClass.a = 5
                myClass.b = 2
            }
        }
    }
}
```

If you execute this example, you will see the fragment update as the paper
is clicked.

All of this explains why state must be immutable, but what about the first
rule? The reason state must be created deterministically has to do with how
a local function variable is extracted over multiple function calls. When
created, state variables are placed into a list. This list is then "iterated"
when the fragment is rendered. To visualize:

```kotlin
// In a fragment

// declaration          State list  state index
var a by useState(0) // [a]         0
var b by useState(0) // [a, b]      1
var c by useState(0) // [a, b, c]   2
```

This means that if state is declared in a non deterministic order, you may
get the wrong piece of state.

> It is possible to get the property name in a Delegate which could be used
  to identify the property across renders. The stability of this needs some
  investigation, but it may be implemented in the future which would remove
  this restriction.