# Day 2 – Practical Work: Kotlin

****Tool:** https://play.kotlinlang.org

Write all exercises in **one single file** with one `main()` function.
Put a comment before each exercise: `// Exercise 1`, `// Exercise 2`…

---

## Part A – Warm-up (Exercises 1–5)

### Exercise 1 – The Nullable Bio (variables)
1. Create a `val` for your `firstName` (String).
2. Create a nullable `var` for `middleName` (`String?`) and set it to `null`.
3. Create a `val` for `age` (Int).
4. Print using string templates (`$`): `name: [First] [Middle] Age: [Age]`
5. Use the Elvis operator (`?:`) so that a `null` middle name prints `N/A`.

### Exercise 2 – Notification Priority (`when`)
1. Create a variable `priority` (Int) between 1 and 4.
2. Use a `when` expression to print:
   - 1 → `Red: Critical Error`
   - 2 → `Orange: Warning`
   - 3 → `Yellow: Info`
   - anything else → `Green: System Normal`
3. Change the value to test every branch.

### Exercise 3 – Discount Calculator (functions)
1. Write `calculatePrice(price: Double, discountPercent: Int)` that returns the final price.
2. Give `discountPercent` a **default value** of `0`.
3. Call it twice: `calculatePrice(100.0, 20)` and `calculatePrice(50.0)`.

### Exercise 4 – Song Library (classes)
1. Create a class `Song` with `title`, `artist` (String) and `playCount` (Int).
2. Add a function `isPopular()` that returns `true` if `playCount > 1000`.
3. Create a song in `main()` and print its info and whether it is popular.

### Exercise 5 – Shopping Cart (collections and lambdas)
1. `val prices = listOf(10, 200, 5, 45, 12, 100)`
2. `expensiveItems`: only prices greater than 40 (`filter`).
3. `withTax`: add 10% to each expensive item (`map`).
4. Print `withTax`. *Do you notice something strange in the numbers? Why?*

---

## Part B – Music Player (Exercises 6–9)

Start with this model:

```kotlin
data class Track(val title: String, val artist: String, val durationSec: Int, val plays: Int = 0)

val playlist = listOf(
    Track("Get Lucky", "Daft Punk", 369, plays = 120),
    Track("One More Time", "Daft Punk", 320, plays = 300),
    Track("Alors on danse", "Stromae", 206, plays = 250),
    Track("Papaoutai", "Stromae", 232, plays = 410),
    Track("La Vie en rose", "Édith Piaf", 187, plays = 90)
)
```

### Exercise 6 – Playlist statistics
Using only collection functions (no `for` loops), print:
1. The total duration of the playlist, in seconds (`sumOf`).
2. The title of the most played track (`maxByOrNull`).
3. The titles of the top 3 tracks by plays (`sortedByDescending` + `take`).
4. How many tracks each artist has (`groupBy`).
5. The titles of the tracks longer than 5 minutes.

### Exercise 7 – Immutable update
1. Write `fun play(tracks: List<Track>, title: String): List<Track>` that returns a **new** list where the track with that title has `plays + 1`. Use `map` and `copy`.
2. Call it twice for "La Vie en rose" and print the plays of the old and the new list.
3. Explain in a comment: why is the original `playlist` unchanged?

### Exercise 8 – Player state (sealed interface)
1. Create:
   ```kotlin
   sealed interface PlayerState {
       data object Stopped : PlayerState
       data class Playing(val track: Track) : PlayerState
       data class Paused(val track: Track, val positionSec: Int) : PlayerState
   }
   ```
2. Write `fun describe(state: PlayerState): String` with a `when` that returns:
   `⏹ Stopped`, `▶ Playing <title> – <artist>`, `⏸ Paused <title> at <position>`.
3. Create a list of states (stopped → playing → paused → stopped) and print each one.
4. Remove one branch of the `when`. What does the compiler say? Why is this useful?

### Exercise 9 – Bonus
1. Write an **extension function** `fun Int.toMinSec(): String` that turns `185` into `"3:05"`. Use it in Exercises 6 and 8.
2. Write `fun filterTracks(tracks: List<Track>, predicate: (Track) -> Boolean): List<Track>` **without** using `filter` (use a `for` loop). Call it with a trailing lambda: `filterTracks(playlist) { it.artist == "Stromae" }`.

---

## Delivery – Dropbox: https://www.dropbox.com/request/6lxf8ry06ao1pf5pk7y2
