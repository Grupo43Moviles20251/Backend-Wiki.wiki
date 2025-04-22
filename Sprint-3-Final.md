
<details>
 <summary><h1>Contributions</h1></summary>
   <details>
 <summary><h3>Juan Leonardo Rangel Barrera Contributions:</h3></summary>

### Sprint 3
</details>

<details>
 <summary><h3>Francois Morales Segura Contributions:</h3></summary>


### Sprint 3
 
</details>

<details>
 <summary><h3>Josue Vega Contributions:</h3></summary>

### Sprint 3

 
</details>

<details>
 <summary><h3> Santiago Molina Contributions:</h3></summary>

### Sprint 3

</details>

</details>

# Implemented Features

## Sprint 2

# Implemented Business Questions.

Type 1: What is the users number of each device? leo

# Multithreading Strategy

## Kotlin

The Kotlin application uses **coroutines and multithreading** as a strategy to improve performance, responsiveness, and user experience.  
In Kotlin, **coroutines** allow asynchronous code execution without blocking the main thread. This is crucial in Android, where the **main thread** is dedicated to UI rendering and user interactions. Blocking it with disk or network operations would lead to poor performance or even ANRs (Application Not Responding).

---

## Threads & Dispatchers in Kotlin

Coroutines are lightweight and can be launched on different threads using Kotlin’s `Dispatchers`:

- `Dispatchers.Main`: for updating the UI.
- `Dispatchers.IO`: for input/output operations like SharedPreferences or Firebase.
- `Dispatchers.Default`: for CPU-intensive operations.

Using these correctly helps ensure that the **main thread stays free for UI updates**, while background operations (like reading favorites or saving them) are handled elsewhere.

---

## Implementation in Our App

We implemented **multithreading** with `Dispatchers.IO` in the `FavoriteRepository`, where we manage favorites using `SharedPreferences`.

### FavoriteRepository (Concurrency at the Repository Layer)

All read and write operations to local storage (`SharedPreferences`) are done inside coroutines using `withContext(Dispatchers.IO)`:

```kotlin
suspend fun addFavorite(restaurant: Restaurant) = withContext(Dispatchers.IO) {
    val favorites = getFavoriteNames().toMutableSet()
    favorites.add(restaurant.name)
    saveFavoriteNames(favorites)
}

suspend fun getFavorites(allRestaurants: List<Restaurant>): List<Restaurant> = withContext(Dispatchers.IO) {
    val favorites = getFavoriteNames()
    allRestaurants.filter { it.name in favorites }
}

# Local Storage Strategy

## Kotlin

