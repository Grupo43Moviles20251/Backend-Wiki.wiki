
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

**In Flutter**

- Implementation of the Type 4 BQ question about orders per product

- Implementation of eventual connectivity strategies in all features

- Implementation of the profile page

- Implementation of profile page editing

- Implementation of one local storage strategy

- Implementation of one cache strategy

- Implementation of the endpoint in the analytics engine to retrieve the most ordered products

- Modification of the Analytics Manager to fetch the most ordered  products in the application

 
</details>

<details>
 <summary><h3> Santiago Molina Contributions:</h3></summary>

### Sprint 3
**In Flutter**

- Implementation of the Type 3 BQ question about features in RestaurantDetail Screen

- Implementation of cache strategy for images

- Implementation of the Favorites Screen

- Implementation of local storage strategy for the Favorite Restaurants

- Implementation of 3 Multithreading strategies for fetch restaurants

- Implementation of the endpoint in the analytics engine to retrieve the analytics of the RestaurantDetail feeatures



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

## Sprint 3

1. **Restaurant Detail Page**  
   A detailed view of each restaurant that displays information such as name, description, address, opening hours, image, and rating. This page is accessed by tapping on a restaurant card.

2. **Order Items from Detail Page**  
   Users can browse the menu and select items directly from the restaurant detail page. Selected items are added to a shopping cart for checkout.

3. **Favorites Page**  
   A dedicated screen that lists all restaurants the user has marked as favorites. This allows users to quickly access their preferred restaurants.

4. **Profile Page**  
   Displays user-specific information such as name, email, and profile photo. It also provides options for managing account preferences.

5. **Edit Profile Page**  
   Enables users to update their personal information, including name, email, and profile picture, with real-time validation and feedback.


# Implemented Business Questions.

- Type 1: What is the users number of each model of mobile device?
- Type 2: What restaurants have been the most liked this month?
- Type 3: What is the relative usage frequency of the 'Directions' feature versus the 'Order' feature?"
- Type 4: What are the top-selling products across all restaurants on the platform?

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


## Flutter

### Sign In / Log In Screen

| Feature / Screen       | Log In Screen |
|------------------------|----------------|
| **Event Description**  | The user tries to log in while offline. |
| **System Response**    | A `ScaffoldMessenger` displays a message informing the user that login is not possible due to no internet connection. Once internet is restored, the user can tap the button again to retry. |
| **Possible Antipatterns** | `#1 Blocked Application`, `#3 Non-informative message` |
| **Caching + Retrieving Strategy** | N/A |
| **Storage Type**       | N/A |
| **Stored Data Type**   | N/A |
| **Rationale**          | Login relies on backend and Firebase authentication services. Without internet, login is impossible. To avoid silent failure or app freezing, a clear message is shown using `ScaffoldMessenger`. When internet is back, login can proceed normally. |

### Forgot Password Screen

| Feature / Screen       | Forgot Password Screen |
|------------------------|----------------|
| **Event Description**  | The user tries to reset their password while offline. |
| **System Response**    | A `ScaffoldMessenger` notifies the user that password reset is not possible without an internet connection. |
| **Possible Antipatterns** | `#1 Blocked Application`, `#3 Non-informative message` |
| **Caching + Retrieving Strategy** | N/A |
| **Storage Type**       | N/A |
| **Stored Data Type**   | N/A |
| **Rationale**          | Resetting a password requires real-time communication with Firebase. The system avoids blocking behavior or confusing errors by notifying the user clearly when there's no internet. |

### Home Page

| Feature / Screen       | Home Screen |
|------------------------|-------------|
| **Event Description**  | The user opens the Home Page while offline. |
| **System Response**    | If cached restaurants are available, they are shown. If not, a page is displayed informing the user that no internet or products are available. |
| **Possible Antipatterns** | `#1 Empty State`, `#2 Non-resilient Application`, `#4 Silent Failure` |
| **Caching + Retrieving Strategy** | Network fallback to cache; Cache is populated after successful API call. |
| **Storage Type**       | SharedPreferences |
| **Stored Data Type**   | Restaurant objects and images |
| **Rationale**          | Showing cached restaurants when offline keeps the app usable. If no cache exists, the user is informed appropriately, maintaining clarity and usability. |

### Detail Restaurant Page

| Feature / Screen       | Detail Restaurant |
|------------------------|----------------|
| **Event Description**  | The user opens a restaurant's detail page while offline. |
| **System Response**    | Cached restaurant data is displayed normally. Order and Google Maps buttons are disabled |
| **Possible Antipatterns** | `#1 Blocked Application`, `#3 Non-informative message` |
| **Caching + Retrieving Strategy** | Cached restaurant details |
| **Storage Type**       | Local file storage or database |
| **Stored Data Type**   | Restaurant information |
| **Rationale**          | Viewing details is allowed offline via cache. However, actions that require internet (ordering, directions) are blocked with a clear message to prevent confusion. |

### Favorites Page

| Feature / Screen       | Favorites Page |
|------------------------|----------------|
| **Event Description**  | The user opens the favorites page while offline. |
| **System Response**    | A message is shown indicating there's no internet. Once internet is back, the system notifies the user and loads favorites from local relational database. |
| **Possible Antipatterns** | `#2 Non-resilient Application`, `#3 Non-informative message` |
| **Caching + Retrieving Strategy** | Favorites stored and retrieved locally |
| **Storage Type**       | Relational database (e.g., Room) |
| **Stored Data Type**   | Favorite restaurant entries |
| **Rationale**          | Ensures favorites are accessible offline while still notifying users about changes in connectivity. Feedback on reconnection improves trust and interactivity. |

### Search Page

| Feature / Screen       | Search Page |
|------------------------|----------------|
| **Event Description**  | The user tries to search while offline. |
| **System Response**    | A message is displayed informing the user that search and filtering are unavailable without internet. A retry connection button is shown. |
| **Possible Antipatterns** | `#1 Blocked Application`, `#3 Non-informative message` |
| **Caching + Retrieving Strategy** | N/A |
| **Storage Type**       | N/A |
| **Stored Data Type**   | N/A |
| **Rationale**          | Searching requires real-time API calls. Disabling the feature with feedback and retry option improves UX by clearly communicating the limitation. |

### Maps Page

| Feature / Screen       | Maps Page |
|------------------------|----------------|
| **Event Description**  | The user opens the map while offline. |
| **System Response**    | A message is displayed indicating that maps cannot be used without internet. A retry connection button is provided. |
| **Possible Antipatterns** | `#1 Blocked Application`, `#3 Non-informative message` |
| **Caching + Retrieving Strategy** | N/A |
| **Storage Type**       | N/A |
| **Stored Data Type**   | N/A |
| **Rationale**          | Maps require connectivity to load and display data. Clear feedback with retry improves transparency and avoids poor user perception. |

### Profile Page

| Feature / Screen       | Profile Page |
|------------------------|----------------|
| **Event Description**  | The user opens the profile page while offline. |
| **System Response**    | Profile page displays normally. However, Edit and Sign Out buttons are disabled and a message is shown indicating internet is required. |
| **Possible Antipatterns** | `#1 Blocked Application`, `#3 Non-informative message` |
| **Caching + Retrieving Strategy** | Profile image cached (if previously loaded) |
| **Storage Type**       | Local file storage |
| **Stored Data Type**   | Profile image |
| **Rationale**          | While read-only access is allowed offline, edit and sign-out actions require network access. Disabling them with a message keeps UX clear and avoids unexpected behavior. |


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
| **Restaurants** |  To keep some restaurants accessible without internet to improve user experience. | **hybrid**<br>**local:** SharedPreferences<br>**remote:** Firebase Collections |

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
# Flutter

| What is saved?           | Why is it saved?                                                                 | Where is it saved?                                                                 |
|--------------------------|----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| User Credentials         | To maintain the session and access user data without needing to re-login         | **hybrid**<br>local: Firebase Auth cache<br>remote: Firebase Authentication backend |
| User Information         | To keep the basic user information without an internet connection                | **hybrid**<br>local: Firebase Collections cache<br>remote: Firebase Collections     |
| Favorite Restaurants     | To save the user's favorite restaurants and persist them across sessions         | local: SQLite (sqflite database)                                                  |
| Restaurants Cache        | To improve performance by caching restaurant data for offline use                | local: SharedPreferences                                                          |

## Local Storage with sqflite (Favorites Feature)

The favorites functionality is implemented using the sqflite plugin, which enables Flutter apps to use a SQLite database for local data persistence. Unlike SharedPreferences, which is designed for simple key-value pairs, SQLite is more robust and suitable for structured data like tables of favorite restaurants.



![image](https://github.com/user-attachments/assets/ef7f35f2-2640-44bf-b067-229d7804b939)



### 📁 FavoritesViewModel Overview

The FavoritesViewModel manages the favorite restaurants list using a SQLite database stored locally. It also exposes a stream to notify the UI of any changes in the favorites list.

```dart
class FavoritesViewModel extends ChangeNotifier {
  final RestaurantRepository _repo = RestaurantRepository();
  List<Restaurant> favorites = [];
  bool isLoading = true;
  static Database? _database;
  
  final StreamController<List<Restaurant>> _favoritesStreamController =
    StreamController<List<Restaurant>>.broadcast();
  Stream<List<Restaurant>> get favoritesStream => _favoritesStreamController.stream;

  FavoritesViewModel() {
    _initDatabase().then((_) => fetchFavorites());
  }
}

```

## Initializing the SQLite Database

On app launch, the SQLite database is initialized. A table called favorites is created if it does not exist.

```dart
Future<void> _initDatabase() async {
  _database = await openDatabase(
    join(await getDatabasesPath(), 'favorites_database.db'),
    onCreate: (db, version) {
      return db.execute(
        'CREATE TABLE favorites(id INTEGER PRIMARY KEY, name TEXT UNIQUE)',
      );
    },
    version: 1,
  );
}

```

## Checking if a restaurant is a favorite
This method checks if a specific restaurant is stored in the favorites table.

```dart
Future<bool> isFavorite(Restaurant r) async {
  if (_database == null) await _initDatabase();

  final List<Map<String, dynamic>> maps = await _database!.query(
    'favorites',
    where: 'name = ?',
    whereArgs: [r.name],
  );

  return maps.isNotEmpty;
}
```
## Toggling Favorite Status
Adds or removes a restaurant from the favorites table depending on its current status.
```dart
Future<void> toggleFavorite(Restaurant r) async {
  if (_database == null) await _initDatabase();

  final isFav = await isFavorite(r);

  if (isFav) {
    await _database!.delete(
      'favorites',
      where: 'name = ?',
      whereArgs: [r.name],
    );
  } else {
    await _database!.insert(
      'favorites',
      {'name': r.name},
      conflictAlgorithm: ConflictAlgorithm.replace,
    );
  }

  await fetchFavorites();
}
```

## Fetching All Favorite Restaurants
This function retrieves all favorite restaurants from the database and filters them from the full list.

```dart
Future<void> fetchFavorites() async {
  isLoading = true;
  notifyListeners();

  try {
    if (_database == null) await _initDatabase();

    final List<Map<String, dynamic>> favMaps = await _database!.query('favorites');
    final Set<String> favNames = favMaps.map((map) => map['name'] as String).toSet();

    final all = await _repo.fetchRestaurants();
    favorites = all.where((r) => favNames.contains(r.name)).toList();

    _favoritesStreamController.add(favorites);
  } catch (e) {
    favorites = [];
    print("Error loading favorites: $e");
  }

  isLoading = false;
  notifyListeners();
}
```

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

In Flutter, **image caching** is essential to avoid loading the same image repeatedly, reducing network requests and improving performance. The `CachedNetworkImage` package is commonly used for this, as it automatically handles caching and reusing images when the network is unavailable.

#### Example: `RestaurantCard` with Cached Images

The `RestaurantCard` widget uses `CachedNetworkImage` to load and cache restaurant images, improving user experience by displaying images quickly, even when offline.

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

In this code, the CachedNetworkImage widget loads the image from the provided URL and caches it. If the image is already cached, it is loaded from the cache. The placeholder is shown while the image is loading, and the errorWidget is displayed if there is an error loading the image.

## How it works

The CachedNetworkImage widget checks if the image is already cached locally. If it is, it uses the cached image, reducing the need for network requests and improving performance. If not, the image is fetched from the network and cached for future use.

# Caching with LRU (Least Recently Used)

In addition to CachedNetworkImage, we can implement a more efficient caching mechanism with LRU (Least Recently Used) caching. This approach ensures that we keep the most recently accessed images in memory and remove the least used ones when the cache exceeds a set size.

Below is an example implementation of an LRU caching system for images:

```dart
import 'dart:collection';
import 'dart:ui' as ui;

class ProfileImageCache {
  static final ProfileImageCache _instance = ProfileImageCache._internal();
  final int maxSize = 3;  // Maximum number of items in cache
  final LinkedHashMap<String, ui.Image> _cache = LinkedHashMap();

  factory ProfileImageCache() {
    return _instance;
  }

  ProfileImageCache._internal();

  // Get an image from the cache
  ui.Image? get(String key) {
    if (_cache.containsKey(key)) {
      final image = _cache.remove(key);
      _cache[key] = image!;  // Move to the end (most recent)
      return image;
    }
    return null;
  }

  // Add an image to the cache
  void put(String key, ui.Image image) {
    if (_cache.length >= maxSize) {
      final firstKey = _cache.keys.first;  // Least recently used
      _cache.remove(firstKey);
    }
    _cache[key] = image;
  }

  // Clear the cache
  void clear() {
    _cache.clear();
  }
}
```

# Explanation of LRU Cache Implementation

## ProfileImageCache:

- This is a **singleton class** used to manage a cache of profile images.
- The cache is implemented using a `LinkedHashMap`, which:
  - Maintains the order of insertion
  - Allows us to move the most recently used items to the end of the map

## LRU Mechanism:

- **When an image is accessed** (via the `get` method):
  - It is moved to the end of the cache
  - This marks it as the most recently used

- **When adding a new image** with the `put` method:
  - If the cache size exceeds `maxSize`
  - The least recently used image (the first key in the map) is removed

## Cache Size:

- The cache is limited to a `maxSize` (in this case, 3 images)
- You can adjust the size according to your application's needs

## Usage Example: Profile Image with LRU Cache

The following widget demonstrates how to use the `ProfileImageCache` to load and cache profile images with LRU caching.

```dart
import 'package:flutter/material.dart';

import '../Services/profile_image_lru.dart';

class ProfileImageWithLRUCache extends StatefulWidget {
  final String? imageUrl;
  final double radius;
  final bool isOnline;

  const ProfileImageWithLRUCache({
    super.key,
    required this.imageUrl,
    this.radius = 60,
    required this.isOnline,
  });

  @override
  _ProfileImageWithLRUCacheState createState() => _ProfileImageWithLRUCacheState();
}

class _ProfileImageWithLRUCacheState extends State<ProfileImageWithLRUCache> {
  bool _loading = true;
  bool _error = false;

  @override
  void initState() {
    super.initState();
    _loadImage();
  }

  @override
  void didUpdateWidget(ProfileImageWithLRUCache oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (oldWidget.imageUrl != widget.imageUrl) {
      _loadImage();
    }
  }

  void _loadImage() async {
    if (widget.imageUrl == null || widget.imageUrl!.isEmpty) {
      if (mounted) setState(() => _loading = false);
      return;
    }

    if (mounted) {
      setState(() {
        _loading = true;
        _error = false;
      });
    }

    try {
      // 1. Check if the image is cached
      final cachedImage = ProfileImageCache().get(widget.imageUrl!);
      if (cachedImage != null) {
        if (mounted) setState(() => _loading = false);
        return;
      }

      // 2. If not cached and online, load from the network
      if (widget.isOnline) {
        final networkImage = NetworkImage(widget.imageUrl!);
        final stream = networkImage.resolve(ImageConfiguration.empty);

        stream.addListener(ImageStreamListener((info, _) async {
          final image = info.image;
          ProfileImageCache().put(widget.imageUrl!, image);
          if (mounted) setState(() => _loading = false);
        }, onError: (_, __) {
          if (mounted) {
            setState(() {
              _loading = false;
              _error = true;
            });
          }
        }));
      } else {
        // 3. If offline and not cached, show error
        if (mounted) {
          setState(() {
            _loading = false;
            _error = true;
          });
        }
      }
    } catch (e) {
      if (mounted) {
        setState(() {
          _loading = false;
          _error = true;
        });
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return CircleAvatar(
      radius: widget.radius,
      backgroundColor: Colors.grey[200],
      child: _buildImageContent(),
    );
  }

  Widget _buildImageContent() {
    if (widget.imageUrl == null || widget.imageUrl!.isEmpty) {
      return Icon(
        Icons.person,
        size: widget.radius,
        color: Colors.grey[600],
      );
    }

    if (_loading) {
      return CircularProgressIndicator();
    }

    if (_error) {
      return Icon(
        Icons.error,
        size: widget.radius,
        color: Colors.grey[600],
      );
    }

    final cachedImage = ProfileImageCache().get(widget.imageUrl!);
    if (cachedImage != null) {
      return ClipOval(
        child: RawImage(
          image: cachedImage,
          width: widget.radius * 2,
          height: widget.radius * 2,
          fit: BoxFit.cover,
        ),
      );
    }

    return Icon(
      Icons.person,
      size: widget.radius,
      color: Colors.grey[600],
    );
  }
}


```
# Explanation of ProfileImageWithLRUCache

**ProfileImageWithLRUCache**: This widget uses the ProfileImageCache to load and display a profile image.

**Image Loading**:
- Checks if image is available in cache
- If not cached and device is online:
  - Loads from network
  - Stores in cache
- If offline and not cached:
  - Displays error

**LRU Cache**:
- ProfileImageCache uses LRU logic
- Manages cache size by removing least recently used images

This approach efficiently manages cached images, keeping most recently used images available while limiting memory usage.


# Ethics Video

[Ethics Video](https://youtu.be/iD2eRv8IHLY)