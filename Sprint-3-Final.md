
<details>
 <summary><h1>Contributions</h1></summary>
   <details>
 <summary><h3>Juan Leonardo Rangel Barrera Contributions:</h3></summary>

### Sprint 3

**In Kotlin**

- Implementation of the type 1 BQ question about users per mobile device.

- Implementation of the multithreading strategy.

- Implementation of the Favorites Screen.

- Implementation of one Local Storage Strategy.

- Implementation of one cache strategy.


</details>

<details>
 <summary><h3>Francois Morales Segura Contributions:</h3></summary>

###Sprint 3

- Implementation of the Detail Screen
- Cache management for the Home Screen
- Cache management for the Detail Screen
- Cache management for the Favorites Screen
- Internet connectivity detection for the application
- Implementation of the endpoint in the analytics engine to retrieve the most liked restaurants of the month
- Modification of the Analytics Manager to fetch the most liked restaurants in the application
- Creation of a new collection in Firebase for the implemented Big Query
- Development of a Type 2 Big Query (BQ Type 2)
- Implementation of the "No Internet Connection" screen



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

1. In the map screen, the map shows with markers the locations of restaurants that are nearby to the user location and allows with a button to use google maps to indicate the best route to the restaurant.

2. Use the google maps code API and the google play map services to show the user the locations of restaurants near them.

3. The home screen shows all the restaurants.

4. The search screen shows the restaurants filtered by search, cafeteria, restaurants or supermarkets.

5. Profile screen that shows basic information about the user.

6. Login, sign up and forgot password screens that are useful for the login or registering flow.

# Implemented Business Questions.

- Type 1: What is the users number of each model of mobile device?
- Type 2: What restaurants have been the most liked this month?
- Type 3: What is the relative usage frequency of the 'Directions' feature versus the 'Order' feature?"

# Eventual Connectivity Strategies

## Kotlin

### Login Screen

| Feature / Screen       | Log In Screen |
|------------------------|----------------|
| **Event Description**  | The user tries to sign in using email/password or Google Sign-In while there is no internet connection. |
| **System Response**    | The system will notify the user to log in when internet connection is available.  |
| **Possible Antipatterns** | `#1 Blocked Application`, `#3 Non-informative message` |
| **Caching + Retrieving Strategy** | N/A |
| **Storage Type**       | N/A |
| **Stored Data Type**   | N/A |
| **Rationale**          | The login process requires real-time communication with Backend and Firebase Authentication services. If the user is offline, any attempt to sign in will fail. To maintain a good user experience and avoid silent failures or freezes, the system detects the lack of connectivity and displays a clear, non-blocking message. This avoids security risks and confusion that could arise from storing or attempting to cache sensitive credentials without authentication. |

| Feature / Screen       | Log In Screen |
|------------------------|----------------|
| **Event Description**  | The user tries to sign in but losses internet connection while the app is checking his credentials. |
| **System Response**    | The system will notify the user that there was an error during the credential verification.  |
| **Possible Antipatterns** | `#1 Blocked Application`, `#3 Non-informative message` |
| **Caching + Retrieving Strategy** | N/A |
| **Storage Type**       | N/A |
| **Stored Data Type**   | N/A |
| **Rationale**          | Since sign-in depends on real-time server access to validate credentials, an unexpected loss of connectivity can prevent the authentication process from completing. Clearly notifying the user about the connectivity issue helps avoid confusion and sets clear expectations for when to retry. This approach enhances the user experience by providing specific error information and reducing the frustration caused by vague or stalled actions. |

### Sign Up screen

| Feature / Screen       | Sign Up Screen |
|------------------------|----------------|
| **Event Description**  | The user tries to sign up (create user) using email/password while there is no internet connection. |
| **System Response**    | The system will notify the user to try the register later when internet connection is available.  |
| **Possible Antipatterns** | `#1 Blocked Application`, `#3 Non-informative message` |
| **Caching + Retrieving Strategy** | N/A |
| **Storage Type**       | N/A |
| **Stored Data Type**   | N/A |
| **Rationale**          | The Sign Up process requires real-time communication with Backend and Firebase Registering services. If the user is offline, any attempt to register  will fail. To maintain a good user experience and avoid silent failures or freezes, the system detects the lack of connectivity and displays a clear, non-blocking message. This avoids security risks and confusion that could arise from storing or attempting to cache sensitive credentials without authentication. |

### ForgotPassword Screen

| Feature / Screen       | Forgot Password Screen |
|------------------------|----------------|
| **Event Description**  |  |
| **System Response**    | The system will notify the user to try the password change later when internet connection is available.  |
| **Possible Antipatterns** | `#1 Blocked Application`, `#3 Non-informative message` |
| **Caching + Retrieving Strategy** | N/A |
| **Storage Type**       | N/A |
| **Stored Data Type**   | N/A |
| **Rationale**          | The password change process requires real-time communication with Firebase auth services. If the user is offline, any attempt to request password change  will fail. To maintain a good user experience and avoid silent failures or freezes, the system detects the lack of connectivity and displays a clear, non-blocking message. |

### Profile screen



| Feature / Screen       | Profile Screen |
|------------------------|----------------|
| **Event Description**  | The user tries to view their profile photo while offline. |
| **System Response**    | If a photo has been previously uploaded, it is shown from cache. Otherwise, a generic placeholder image is displayed. |
| **Possible Antipatterns** | `#3 Non-informative message` (if fallback image is shown without any context) |
| **Caching + Retrieving Strategy** | Coil image caching + local storage fallback |
| **Storage Type**       | Local file storage (e.g., internal directory or cache) |
| **Stored Data Type**   | Profile image (bitmap or URI) |
| **Rationale**          | To support offline access and improve user experience, the app uses image caching and local storage. This ensures that if a user has previously set a profile photo, they can still view it even without internet access. A fallback image avoids blank states. |



| Feature / Screen       | Profile Screen |
|------------------------|----------------|
| **Event Description**  | The user tries to change their profile photo when offline. |
| **System Response**    | A Toast message informs the user that changing the profile picture requires an internet connection. |
| **Possible Antipatterns** | `#1 Blocked Application`, `#3 Non-informative message` (if no feedback is given) |
| **Caching + Retrieving Strategy** | N/A |
| **Storage Type**       | N/A |
| **Stored Data Type**   | N/A |
| **Rationale**          | Updating a profile photo requires uploading a new image to Firebase Storage. Without internet, this operation cannot proceed. A clear Toast message avoids confusion or app freeze, maintaining usability. |

| Feature / Screen       | Home Screen |
|-------------------------|-------------|
| **Event Description**   | The user tries to access the Home Screen while offline. |
| **System Response**     | A cached list of restaurants is displayed if available. If no cache exists, an informative message is shown to the user. |
| **Possible Antipatterns** | `#1 Empty State`, `#2 Non-resilient Application`, `#4 Silent Failure` |
| **Caching + Retrieving Strategy** | network falling back to cache y Cached on network response |
| **Storage Type**        | Local file storage (SharedPreferences) |
| **Stored Data Type**    | Restaurant objects and restaurant images |
| **Rationale**           | Displaying a cached list of restaurants when offline ensures the user can still interact with the application and access relevant information. This maintains a seamless experience, improves perceived reliability, and reduces frustration during temporary connectivity issues. |

| Feature / Screen       | Detail Screen |
|-------------------------|---------------|
| **Event Description**   | The user tries to access a restaurant's detail view while offline. |
| **System Response**     | The cached details of the restaurant are displayed. If no cache exists for the detail restaurante, an informative message is shown to the user. Additionally, instead of loading the live map, a static placeholder image indicating "No Internet Connection" is shown. |
| **Possible Antipatterns** | `#1 Empty State`, `#2 Non-resilient Application`, `#4 Silent Failure` |
| **Caching + Retrieving Strategy** | network falling back to cache y Cached on network response. For the map, a static image is displayed when offline to prevent loading errors. |
| **Storage Type**        | Local file storage (SharedPreferences) |
| **Stored Data Type**    | Restaurant detail object |
| **Rationale**           | Caching restaurant details ensures that users can still view essential information about a restaurant when offline. Replacing the map view with a static "No Internet Connection" image avoids application crashes or broken UI elements, preserving app stability. This combined approach maintains usability, improves the user experience during network issues. |

| Feature / Screen       | Favorites Screen |
|-------------------------|------------------|
| **Event Description**   | The user tries to access their list of favorite restaurants while offline. |
| **System Response**     | A cached list of favorite restaurants is displayed if available. |
| **Possible Antipatterns** | `#1 Empty State`, `#2 Non-resilient Application`, `#4 Silent Failure` |
| **Caching + Retrieving Strategy** | network falling back to cache y Cached on network response |
| **Storage Type**        | Local file storage (SharedPreferences) |
| **Stored Data Type**    | Restaurant objects and restaurant images |
| **Rationale**           | Displaying cached favorite restaurants allows users to continue viewing and interacting with their saved places even when offline. This enhances user trust and continuity, ensuring the app feels consistent and reliable regardless of network conditions. |

| Feature / Screen       | Search Screen |
|-------------------------|---------------|
| **Event Description**   | The user tries to perform a search while offline or access the searchview |
| **System Response**     | A static image indicating "No Internet Connection" and an informative message are displayed. No search results are shown. |
| **Possible Antipatterns** | `#1 Empty State`, `#3 Non-informative Message`, `#5 Unexpected Behavior` |
| **Caching + Retrieving Strategy** | N/A |
| **Storage Type**        | N/A |
| **Stored Data Type**    | N/A |
| **Rationale**           | Since search functionality requires a live connection to fetch updated results, it is not possible to cache searches. Instead, clearly informing the user through a message and an image prevents confusion, avoids empty screens, and maintains a good user experience by providing clear feedback about the connectivity issue. |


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

We implemented **multithreading** with `Dispatchers.IO` in the `BackendServiceAdapter` and `FavoriteRepository`, where we manage favorites using `SharedPreferences`.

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
```

###  `BackendServiceAdapter` (Network Calls with Concurrency)

All network operations are encapsulated within `Dispatchers.IO` coroutines to ensure that they are executed on a thread optimized for blocking IO operations like HTTP requests.

```kotlin
suspend fun fetchRestaurants(): Result<List<RestaurantDto>> = withContext(Dispatchers.IO) {
    try {
        val request = Request.Builder().url("${Constants.BASE_URL}/restaurants").build()
        val response = client.newCall(request).execute()

        if (response.isSuccessful) {
            val body = response.body?.string() ?: return@withContext Result.failure(Exception("Empty body"))
            Result.success(parseRestaurantsJson(body))
        } else {
            Result.failure(Exception("HTTP ${response.code}: ${response.message}"))
        }
    } catch (e: Exception) {
        Result.failure(e)
    }
}
```


## Flutter

### Isolates for Background Processing

In Flutter, **isolates** are used to perform tasks in parallel without blocking the main thread. This is especially useful for data-intensive tasks like parsing JSON or processing large datasets. In our app, isolates are used to offload the parsing of restaurant data in the `BackendServiceAdapterImpl` class, ensuring that the UI thread remains free for rendering.

```dart
Future<List<Restaurant>> _processInIsolate(String jsonData) async {
  final receivePort = ReceivePort();
  await Isolate.spawn(
    _parseRestaurantsJson,
    _IsolateData(receivePort.sendPort, jsonData),
  );
  final restaurants = await receivePort.first;
  return restaurants as List<Restaurant>;
}

static void _parseRestaurantsJson(_IsolateData data) {
  final jsonList = json.decode(data.jsonData) as List;
  final restaurants = jsonList.map((json) => Restaurant.fromJson(json)).toList();
  data.sendPort.send(restaurants);
}
```

This implementation uses **isolates** to offload the task of **JSON parsing** to a separate thread, preventing the UI thread from being blocked and ensuring smooth user interaction.

### Streams for Real-Time Data

**Streams** are utilized to manage real-time data updates. In this app, streams are employed in view models like `HomeViewModel`, `FavoritesViewModel`, and `SearchViewModel` to emit restaurant and favorite data whenever they change. The UI listens to these streams and rebuilds automatically when the data changes, ensuring that the user always sees the most up-to-date information.

```dart
final StreamController<List<Restaurant>> _restaurantsStreamController = StreamController<List<Restaurant>>.broadcast();
Stream<List<Restaurant>> get restaurantsStream => _restaurantsStreamController.stream;
```

By using streams, the app ensures that the UI stays in sync with the data, providing real-time updates whenever the restaurant list or favorites are updated.

### Futures and Async for Asynchronous Operations

**Futures** and **async/await** are fundamental for handling operations that take time to complete, like network requests or database reads/writes. These operations run asynchronously, which prevents blocking the main UI thread and keeps the app responsive.

```dart
Future<List<Restaurant>> fetchRestaurants() async {
  try {
    final response = await http.get(Uri.parse('$baseUrl/restaurants'));
    if (response.statusCode == 200) {
      return _processInIsolate(response.body);
    } else {
      throw Exception('Error fetching restaurants');
    }
  } catch (e) {
    print("Error in fetchRestaurants: $e");
    return [];
  }
}
```

In this example, **network requests** to fetch restaurants are handled using `async/await`, ensuring that the app can continue to function smoothly while waiting for the response from the backend.



# Local Storage Strategy

## Kotlin

| what is saved?       | why is it saved?                                                                 | where is it saved?                                      |
|----------------------|----------------------------------------------------------------------------------|----------------------------------------------------------|
| **User Credentials** | To maintain the session and access user data without needing to re-login        | **hybrid**<br>**local:** Firebase Auth cache<br>**remote:** Firebase Authentication backend |
| **User Information** | To keep the basic user information with-out internet connection        | **hybrid**<br>**local:** Coil cache (LRU)<br>**remote:** Firebase Collections |
| **Favorites restaurant** | Because its a way to save the favorites locally using SharedPreferences        | **local:** SharedPreferences<br> |
| **Restaurants** |        | **hybrid**<br>**local:** SharedPreferences<br>**remote:** Firebase Collections |

## Local Storage with SharedPreferences (`FavoriteRepository`)

The `FavoriteRepository` provides a local persistence mechanism for user favorites using Android's `SharedPreferences`. This technique allows the app to store simple data (e.g., favorite restaurant names) locally and retrieve it across sessions.

![image](https://github.com/user-attachments/assets/a2461641-52b9-4a1c-8ee1-5f90ea0c8f07)


### How It Works

The `FavoriteRepository` class handles saving and retrieving a `Set<String>` representing the names of favorite restaurants using `SharedPreferences`.
All operations are executed inside `Dispatchers.IO` coroutines to ensure smooth app performance by avoiding main thread blocking.

`SharedPreferences` was chosen instead of heavier solutions like Room or DataStore because the favorites data is small and simple (only strings), making a lightweight key-value storage approach ideal for this case.

#### 1. **Storing Favorite Restaurant Names**

```kotlin

private val sharedPreferences: SharedPreferences = context.getSharedPreferences(
        PREFS_NAME, Context.MODE_PRIVATE
    )

private fun saveFavoriteNames(favorites: Set<String>) {
    sharedPreferences.edit()
        .putStringSet(FAVORITES_KEY, favorites)
        .apply()
}

```

### Retrieving favorite restaurant names
```kotlin
private fun getFavoriteNames(): Set<String> {
    return sharedPreferences.getStringSet(FAVORITES_KEY, emptySet()) ?: emptySet()
}
```

### Managing favorites

```kotlin
suspend fun addFavorite(restaurantName: String) = withContext(Dispatchers.IO) {
    val favorites = getFavoriteNames().toMutableSet()
    favorites.add(restaurantName)
    saveFavoriteNames(favorites)
}

suspend fun removeFavorite(restaurantName: String) = withContext(Dispatchers.IO) {
    val favorites = getFavoriteNames().toMutableSet()
    favorites.remove(restaurantName)
    saveFavoriteNames(favorites)
}

suspend fun isFavorite(restaurantName: String): Boolean = withContext(Dispatchers.IO) {
    getFavoriteNames().contains(restaurantName)
}
```

### Constants

```kotlin

companion object {
        private const val PREFS_NAME = "favorites_prefs"
        private const val FAVORITES_KEY = "favorites_list"
    }
```

### Why SharedPreferences?

- Lightweight: Ideal for small datasets like names of favorite restaurants.
- Simple Setup: No need for database schemas or migrations.
- Asynchronous: Works easily with Kotlin Coroutines for background execution.
- Fast Access: Minimal latency for key-value data reads and writes.

SharedPreferences provides an efficient, low-overhead method for managing simple user preferences without impacting app performance.

## Flutter

| What is saved?              | Why is it saved?                                                                 | Where is it saved?                                          |
|-----------------------------|----------------------------------------------------------------------------------|------------------------------------------------------------|
| **User Credentials**         | To maintain the session and access user data without needing to re-login        | **hybrid**<br>**local:** Firebase Auth cache<br>**remote:** Firebase Authentication backend |
| **User Information**         | To keep the basic user information without an internet connection               | **hybrid**<br>**local:** Firebase Collections cache<br>**remote:** Firebase Collections |
| **Favorite Restaurants**     | To save the favorite restaurants locally, allowing persistence across sessions  | **local:** SharedPreferences |
| **Restaurants Cache**        | To improve performance by caching restaurant data for offline use               | **local:** SharedPreferences |

## Local Storage with SharedPreferences (`FavoritesRepository`)

The `FavoritesRepository` provides a local persistence mechanism for user favorites using Flutter's `SharedPreferences`. This technique allows the app to store simple data (e.g., favorite restaurant names) locally and retrieve it across sessions, even when offline.

### How It Works

`SharedPreferences` is used to save and retrieve a `Set<String>` representing the names of favorite restaurants. The operations are wrapped in `Future` and handled asynchronously to ensure smooth app performance without blocking the UI thread.

#### 1. Storing Favorite Restaurant Names

```dart
class FavoritesRepository {
  static const _key = 'favorite_restaurant_names';

  Future<SharedPreferences> get _prefs async => await SharedPreferences.getInstance();

  Future<void> addFavorite(String restaurantName) async {
    final p = await _prefs;
    final names = await getFavoriteNames();
    names.add(restaurantName);
    await p.setStringList(_key, names.toList());
  }

  Future<Set<String>> getFavoriteNames() async {
    final p = await _prefs;
    return p.getStringList(_key)?.toSet() ?? <String>{};
  }
}
```

In this example, **SharedPreferences** is used to store a set of favorite restaurant names. The `addFavorite` method adds a restaurant name to the list of favorites, and the list is persisted locally using the `SharedPreferences` API. The data is stored in a key-value pair format.

#### 2. Retrieving Favorite Restaurant Names

```dart
Future<Set<String>> getFavoriteNames() async {
  final p = await _prefs;
  return p.getStringList(_key)?.toSet() ?? <String>{};
}
```

When the user returns to the app, the favorite restaurants are retrieved from **SharedPreferences** and displayed in the UI. The method `getFavoriteNames()` fetches the list of stored favorites and converts it into a `Set<String>` for easy lookup and modification.

# Caching Strategy

## Kotlin

### Profile Image Caching with Coil

The `ProfileScreen` uses [Coil](https://coil-kt.github.io/coil/) to load and cache the user's profile image. This allows the app to display the image even when offline, improving the user experience and reducing repeated network usage.

```kotlin
import coil.compose.rememberAsyncImagePainter
import coil.request.CachePolicy
import coil.request.ImageRequest
```

```kotlin
Image(
    painter = rememberAsyncImagePainter(
        model = ImageRequest.Builder(context)
            .data(photoUrl ?: R.drawable.profileicon) // Fallback image if no URL is available
            .crossfade(true)                          // Smooth transition
            .diskCachePolicy(CachePolicy.ENABLED)     // Enables disk caching
            .build()
    ),
    contentDescription = "Profile Image"
)
```
# Caching Strategy in the Application

The application uses a local caching mechanism based on [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences) and [Gson](https://github.com/google/gson) to store and retrieve restaurant data.  
This strategy allows users to access key features even when offline, maintaining a seamless and resilient experience.

Caching is implemented for the following screens:

- Home Screen
- Favorites Screen
- Detail Screen

The Search Screen does **not** use caching but provides user feedback when offline.

The caching mechanism and logic explained below are primarily demonstrated through the Home Screen examples, but the caching is handled in the same way across other views

---

## 1. Saving Restaurants to Cache

When a successful network response is obtained, the app saves the first five restaurants locally. This allows the app to serve restaurant data even when the user is offline.

```kotlin
fun saveRestaurantsToCache(context: Context, restaurants: List<Restaurant>) {
    val sharedPreferences = context.getSharedPreferences("restaurants_cache", Context.MODE_PRIVATE)
    sharedPreferences.edit() {
        val gson = Gson()
        val json = gson.toJson(restaurants.take(5)) // Save only first 5 restaurants
        putString("restaurants_cache_key", json)
    }
}
```
## 2. Retrieving Restaurants from Cache
When the app is offline, it attempts to load the restaurant list from local storage. This ensures that users can continue interacting with the app without needing a constant network connection.

```kotlin
fun getRestaurantsFromCache(context: Context): List<Restaurant> {
    val sharedPreferences = context.getSharedPreferences("restaurants_cache", Context.MODE_PRIVATE)
    val json = sharedPreferences.getString("restaurants_cache_key", null)
    return if (json != null) {
        val gson = Gson()
        val type = object : TypeToken<List<Restaurant>>() {}.type
        gson.fromJson(json, type)
    } else {
        emptyList()
    }
}

```

## 3. Clearing the Cache
Before saving new restaurant data, the app clears the existing cached data to avoid serving outdated information.

```kotlin
fun clearCache(context: Context) {
    val sharedPreferences = context.getSharedPreferences("restaurants_cache", Context.MODE_PRIVATE)
    sharedPreferences.edit() {
        remove("restaurants_cache_key")
    }
}

```

## 4. Connectivity Detection
The app monitors internet connectivity status using a StateFlow to determine whether to fetch from the network or fallback to cached data.
```kotlin
val connection: StateFlow<Boolean> = connectivityHandler.isConnected
val isConnected = connection.value

```

## 5. Restaurant Retrieval Logic (Network Fallback to Cache)
The ViewModel handles the logic to fetch restaurants based on the connectivity status. If there is an active internet connection, it fetches data from the network and saves it to cache. If offline, it loads data from the cache.

```kotlin
suspend fun getRestaurants(): Result<List<Restaurant>> {
    return if (isConnected) {
        val result = backendServiceAdapter.fetchRestaurants()
        if (result.isSuccess) {
            val dtoList = result.getOrNull() ?: return Result.failure(Exception("Empty result"))
            val domainList = dtoList.map { it.toDomain() }

            saveRestaurantsToCache(context, domainList)
            Result.success(domainList)
        } else {
            Result.failure(result.exceptionOrNull() ?: Exception("Unknown error"))
        }
    } else {
        val cachedRestaurants = getRestaurantsFromCache(context)
        if (cachedRestaurants.isNotEmpty()) {
            Result.success(cachedRestaurants)
        } else {
            Result.failure(Exception("No internet connection and no cached data available"))
        }
    }
}

```

## 6. Cache Usage in HomeScreen and FavoritesScreen
Both HomeScreen and FavoritesScreen use cached restaurant data when offline. This allows the user to continue interacting with their favorite restaurants even without internet access.

```kotlin
val restaurants by viewModel.restaurants.collectAsStateWithLifecycle()

LazyColumn {
    items(restaurants.size) { index ->
        val restaurant = restaurants[index]
        PlaceholderRestaurantCard(
            restaurant = restaurant,
            viewModel = viewModel,
            navController = navController,
            detailViewModel = detailViewModel
        ) {
            viewModel.toggleFavorite(it)
        }
    }
}
```

## 7. Offline Handling in DetailScreen (Including Map Management)
The DetailScreen caches restaurant details and handles the map differently when offline to avoid crashes. When the app is offline, it replaces the live map with a static image indicating that no internet connection is available.

```kotlin
if (isConnected) {
    GoogleMapView(
        modifier = Modifier.fillMaxSize(),
        location = restaurant.location
    )
} else {
    Image(
        painter = painterResource(id = R.drawable.no_internet_map),
        contentDescription = "Offline Map Placeholder",
        contentScale = ContentScale.Crop,
        modifier = Modifier.fillMaxSize()
    )
}

```

## 8. Search Screen Offline Behavior
The SearchScreen does not cache search results. When offline, it displays a "No Internet Connection" image and an informative message to guide the user.

```kotlin
if (!isConnected) {
    Image(
        painter = painterResource(id = R.drawable.no_internet_search),
        contentDescription = "No Internet Connection",
        contentScale = ContentScale.Crop,
        modifier = Modifier.fillMaxSize()
    )
    Text(
        text = "No internet connection. Please check your network settings.",
        textAlign = TextAlign.Center,
        modifier = Modifier
            .fillMaxWidth()
            .padding(16.dp)
    )
}

```

## 9. Error Handling When No Cache is Available
If the user is offline and there is no cached data available, the app displays an error message, ensuring the user is informed of the situation.

```kotlin
if (cachedRestaurants.isEmpty()) {
    showErrorMessage("No internet connection and no cached data available.")
}

```


## Flutter

### Caching Images with `CachedNetworkImage`

In Flutter, **image caching** is essential to avoid loading the same image repeatedly, thus reducing network requests and improving performance. We use the `CachedNetworkImage` package to download and cache images locally. This package automatically handles caching and reusing images from the cache when the network is unavailable.

### Example: `RestaurantCard` with Cached Images

The `RestaurantCard` widget uses `CachedNetworkImage` to load and cache restaurant images. This allows the app to display the images quickly even when offline, providing a better user experience.

```dart
ClipRRect(
  borderRadius: BorderRadius.vertical(top: Radius.circular(15)),
  child: CachedNetworkImage(
    imageUrl: restaurant.imageUrl,  // URL of the image
    height: 150,
    width: double.infinity,
    fit: BoxFit.cover,
    placeholder: (context, url) => Center(child: CircularProgressIndicator()), // Placeholder while image is loading
    errorWidget: (context, url, error) => Icon(Icons.error), // Error image if loading fails
  ),
)
```

In this code, the `CachedNetworkImage` widget is used to load the restaurant image from a URL and cache it locally. The `placeholder` shows a loading spinner while the image is being fetched, and the `errorWidget` displays an error icon if the image fails to load.

### How It Works

When the `CachedNetworkImage` widget is used, it automatically checks if the image is already cached locally. If it is, it will display the cached image immediately, reducing network requests and improving the performance of the app. If the image is not cached, it will be fetched from the network and then cached for future use.

## Caching Restaurant Data

In addition to caching images, **SharedPreferences** is used to cache restaurant data locally for offline usage. When restaurant data is fetched from the network, it is cached in **SharedPreferences** so that it can be quickly accessed when the user is offline.

```dart
class HomeViewModel extends ChangeNotifier {
  static const _cacheKey = 'restaurants_cache';
  static const _cacheDurationKey = 'restaurants_cache_timestamp';
  static const _cacheDuration = Duration(hours: 1); // Cache expires after 1 hour

  Future<void> loadRestaurants() async {
    final prefs = await SharedPreferences.getInstance();
    final isConnected = await connectivityService.isConnected();

    if (isConnected) {
      try {
        restaurants = await _restaurantRepository.fetchRestaurants();
        final cacheData = restaurants.map((r) => r.toJson()).toList();
        await prefs.setString(_cacheKey, json.encode(cacheData));
        await prefs.setInt(_cacheDurationKey, DateTime.now().millisecondsSinceEpoch);
      } catch (e) {
        await _loadFromCache(prefs);
      }
    } else {
      await _loadFromCache(prefs);
    }
  }

  Future<void> _loadFromCache(SharedPreferences prefs) async {
    final cachedData = prefs.getString(_cacheKey);
    final cachedTimestamp = prefs.getInt(_cacheDurationKey) ?? 0;
    final cacheAge = DateTime.now().difference(DateTime.fromMillisecondsSinceEpoch(cachedTimestamp));

    if (cachedData != null && cacheAge < _cacheDuration) {
      final List<dynamic> jsonData = json.decode(cachedData);
      restaurants = jsonData.map((json) => Restaurant.fromJson(json)).toList();
    } else {
      restaurants = [];
    }
  }
}
```

In this example, the list of restaurants is cached in **SharedPreferences**. If the app detects that there is no internet connection, it will use the cached data, ensuring the user has access to restaurant information even while offline.



# Ethics Video

[Ethics Video](https://youtu.be/iD2eRv8IHLY)