# Context Splitting

How many times do you think this will print something?

```spwn
both = () {
    -> return 1
    return 2
}

n = both()
$.print(n)
```

Try compiling it. You'll see both `1` and `2`, even though we only called `both` once!

Normally, `return` ends the execution of a macro. The [arrow](triggerlanguage/2basic_triggers.md) in `-> return 1` lets SPWN keep going as well. One copy of the execution has returned `1`, while the other continues to the next line and returns `2`.

Each copy has its own _context_. You can think of a context as keeping track of the values of your variables and which trigger function you're currently adding triggers to. When the macro finishes, SPWN continues compiling the code after the call once for each of the two contexts. In one, `n` is `1`, and in the other, `n` is `2`.

This is called _context splitting_. So far, everything has happened at [compile time](compiletime.md). We haven't added a single object to the level. So how can we get Geometry Dash to choose between the two results?

## Returning from a trigger function

Let's say we want to toggle on group 10 if the count of item 1 is 5, and group 20 otherwise.

```spwn
is_five = (item: @item) {
    item.if_is(SMALLER_THAN, 5, !{
        -> return false
    })
    item.if_is(EQUAL_TO, 5, !{
        -> return true
    })
    item.if_is(LARGER_THAN, 5, !{
        -> return false
    })
}

if is_five(1i) {
    $.print("compiling context: equal")
    10g.toggle_on()
} else {
    $.print("compiling context: different")
    20g.toggle_on()
}
```

SPWN knows which item we're using (`1i`). What it doesn't know is how many of that item the player will have when the triggers activate.

Let's follow the middle `if_is` call:

1. `!{ ... }` creates a [trigger function](triggerlanguage/3functions.md) with its own start group. Let's call it `100g`.
2. `-> return true` gives the surrounding macro a possible return value of `true` **in the context of group 100**. SPWN can still go on to compile the last `if_is` call.
3. [`item.if_is`](std-docs/item.md) adds an Instant Count trigger. It checks whether the count of item 1 is equal to 5 and targets `100g`.

Now for the interesting part. What triggers go in group 100? We haven't put any in the `!{ ... }` ourselves!

When SPWN gets back to the `if` statement, it has a perfectly ordinary boolean in each context. It compiles the `if` body wherever the result is `true`, and the `else` body wherever it's `false`. So the Toggle trigger from `10g.toggle_on()` ends up in group 100.

Here's how the three cases work, using example group IDs:

| Instant Count condition | Target group | Result of `is_five` | Triggers in that group |
| --- | --- | --- | --- |
| Count < 5 | `99g` | `false` | Toggle on `20g` |
| Count = 5 | `100g` | `true` | Toggle on `10g` |
| Count > 5 | `101g` | `false` | Toggle on `20g` |

You might expect `$.print("compiling context: different")` to run twice. Try it and you'll see it only once! SPWN can _merge_ contexts when they have the same result and the same variables. Here the smaller and larger cases can share the same `else` body.

So you see both messages while compiling, even though only one of the groups gets toggled on when the check runs in the level. The Instant Count triggers do the choosing at runtime. The `if` statement just decides which code to compile in each context.

_**Note:** In versions of the standard library that implement `@item._equal_` for numbers, you can write `if 1i == 5` directly. The [operator implementation](advancedspwn/3impl.md) calls `item.compare(5)`, which uses the same trick to return `-1`, `0` or `1`. Checking which of those numbers is equal to `0` happens at compile time. Older libraries may give you `false` for `1i == 5` without generating any comparisons._

## Using a counter as an array index

Suppose we have three groups, and a [counter](triggerlanguage/5counter.md) that tells us which one to toggle on. The array only exists at compile time, so how do we look up an element using a value that can change during gameplay?

```spwn
groups = [10g, 20g, 30g]
selected = counter(1)
wait(1)

index = selected.to_const(0..3)
$.print(index)
groups[index].toggle_on()
```

`to_const` takes a range or an array of possible values and gives us a separate context for each one. In each context, `index` is a regular number, so SPWN can look up `groups[index]` just like it would look up `groups[1]`.

You'll see all three indices printed when you compile. If the counter is still `1` after the wait, group `20g` will be toggled on in the level.

_**Note:** `0..3` includes `0`, `1` and `2`. If the counter is `3`, none of the generated cases match. Make sure you include all the values you expect. If the only possibilities are `0`, `45` and `90`, you can pass `[0, 45, 90]` instead of `0..91`._

## Keeping the number of contexts down

Let's say we want to toggle on one group from each of two lists. We could use `to_const` twice:

```spwn
lights = [10g, 20g, 30g]
doors = [40g, 50g, 60g]
light = counter(1)
door = counter(2)

i = light.to_const(0..3)
lights[i].toggle_on()

j = door.to_const(0..3)
doors[j].toggle_on()
$.print([i, j])
```

Try compiling this. You'll see **nine pairs** printed. The first `to_const` gives us three contexts, one for each light. In each of those contexts, the second `to_const` gives us another three possibilities for the door.

But why compile the same door selection three times? Which door we open doesn't depend on which light we turn on.

We can use [`to_const_enclosed`](std-docs/counter.md) to keep each split inside a macro. 

```spwn
light.to_const_enclosed(0..3, (i) {
    lights[i].toggle_on()
    $.print(i)
})

door.to_const_enclosed(0..3, (j) {
    doors[j].toggle_on()
    $.print(j)
})
```

Now SPWN is back to a single context by the time it gets to `door.to_const_enclosed`. You'll see three light indices and three door indices.

If you only need an index for a few lines, put those lines inside `to_const_enclosed`. If you need both indices together (for example, to look up `grid[i][j]`), it makes sense to keep both splits.

[**Next page**](advancedspwn/5library-creation.md)
