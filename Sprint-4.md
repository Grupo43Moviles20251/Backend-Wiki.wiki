# Sprint 4 - Final Deliverable

<h2>
Contribution from each student
</h2>

   <details>
 <summary><h4>Juan Leonardo Rangel Barrera Contributions:</h4></summary>

### Sprint 4

**In Kotlin**
- Implementation of the recommendations screen
- Implementation of the BQ type 1 of the sprint 4
- Implementation of micro optimizations
- Implementation of one multi-threading strategy, state control of parts of the screen to avoid re-composition
 - Implementation of one multi-threading strategy, change old deprecated rememberImagePainter to AsyncImage in order to avoid re-composition.
- Implementation of one local storage strategy

</details>

<details>
 <summary><h4>Francois Morales Segura Contributions:</h4></summary>

### Sprint 4

**In Kotlin**
- Implementation of the orders record screen
- Implementation of the BQ type 2 of the sprint 4
- Implementation of micro optimizations
- Implementation of multi-threading strategy for fetching the orders data
- Implementation of cache strategy
- Implementation of eventual connectivity strategies for order record screen
- Implementation of feature for ordering food
- Implementation of the endpoint in the analytics engine for resolving bussiness question

</details>

<details>
 <summary><h4>Josue Vega Contributions:</h4></summary>

### Sprint 4

**In Flutter**


- Implementation of the Type 2 BQ question about cancellation of orders

- Implementation of eventual connectivity strategies in order page and features that did not have this implementation in sprint 3

- Implementation of the order page

- Implementation of Micro Optimization with Http Client

- Implementation of Micro Optimization with Wrapper in HomePage for performance

- Implementation of one local storage strategy

- Implementation of one Multithreading strategy

- Implementation of the endpoint in the analytics engine to retrieve the cancelled orders metrics

- Modification of the Analytics Manager to fetch the cancelled orders metrics


</details>

<details>
 <summary><h4> Santiago Molina Contributions:</h4></summary>

### Sprint 4
**In Flutter**
- Implementation of the Type 3 BQ question about orders during the week

- Implementation of eventual connectivity strategies in recommended page

- Implementation of the recommende page

- Implementation of one local storage strategy 

- Implementation of one Multithreading strategy

- Implementation of one Caching strategy

- Implementation of the endpoint in the analytics engine to retrieve the orders metrics

- Modification of the Analytics Manager to fetch the orders metrics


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

## Sprint 4

1. **Order Page**
Shows the user's past and current orders, including order details, status updates, and delivery information.


2. **Recommendations Page**
Displays personalized suggestions based on user preferences and activity, helping users discover new restaurants or products they might like.


---

## Value Proposition Justification

### **Propose and Justify the Value Proposition of the App**

Our application offers a unique and purpose-driven solution that combats food waste while creating economic and environmental value. By connecting users with surplus food from local restaurants, bakeries, and supermarkets, our app stands out from conventional food delivery platforms.

---

## 1. **Implemented Features**

The value we deliver is tightly connected to the features implemented across our development sprints:

### **Sprint 2**
- **Map Screen:** Shows nearby restaurants with markers and integrates Google Maps for route suggestions.
- **Google Maps API:** Used to dynamically locate and display nearby restaurants.
- **Home Screen:** Displays a list of all participating food providers.
- **Search Screen:** Allows filtering by type – cafeterias, restaurants, or supermarkets.
- **Profile Screen:** Displays user information.
- **Login / Sign Up / Forgot Password Screens:** Enables authentication and account recovery.

### **Sprint 3**
- **Restaurant Detail Page:** Provides name, image, address, description, hours, and ratings.
- **Order Items Feature:** Lets users order from the restaurant’s menu directly.
- **Favorites Page:** Displays a list of favorited restaurants for easy access.
- **Profile Page:** Shows user details like name, email, and profile picture.
- **Edit Profile Page:** Lets users update their information with real-time feedback.

### **Sprint 4**
- **Order Page:** Shows past and active orders with status updates.
- **Recommendations Page:** Offers personalized suggestions based on behavior and preferences.

---

## 2. **Implemented Business Questions**

Business questions helped guide feature development and data collection:

### **Sprint 2**
- **Type 3:** Which app features are used the least by users?
- **Type 3:** Which features have shown a consistent increase in usage over the past three months?
- **Type 2:** What is the average time a user spends browsing food offers in the app?
- **Type 3:** Which moments and screens in the app do users spend the most time on, and how can they be optimized?

### **Sprint 3**
- **Type 1:** What is the users number for each model of mobile device?
- **Type 2:** What restaurants have been the most liked this month?
- **Type 3:** What is the relative usage frequency of the 'Directions' feature versus the 'Order' feature?
- **Type 4:** What are the top-selling products across all restaurants?

### **Sprint 4**
- **Type 1:** What is the users number for each android version?
- **Type 2:** At what time of day do most order cancellations occur?
- **Type 3:** On which days of the week are users placing the most orders in the app?
- **Type 2:** What are the 5 most ordered products per month?

---

## 3. **Collected Data**

From answering the above business questions, we collected:

- User preferences and favorites  
- Interaction logs across app screens and features  
- Device and location metadata  
- Connectivity logs and time-of-use metrics  
- Feature usage trends  
- Purchase behavior and ordering times  

This data feeds directly into our recommendation engine, personalization models, and analytics dashboard for partners.

---

## 4. **Proposed Revenue Model**

- **Freemium Model:** Basic functionality is free; premium features (e.g., exclusive deals, advanced filters) are paid.
- **Advertisements:** Revenue from contextual ads shown to users.
- **Affiliate Model:** Commission earned from transactions or traffic sent to partner restaurants.

---

## 5. **Value Proposition Justification Summary**

### Based on Our Work:
- **Implemented Features** like recommendations, orders, map navigation, and user profiles directly support engagement, usability, and monetization.
- **Business Questions** helped us understand user behavior, popular restaurants, cancellation patterns, and underutilized features—guiding app improvement.
- **Revenue Model** leverages user engagement to generate income via ads, freemium services, and affiliate commissions.
- **Collected Data** supports dynamic pricing, recommendations, analytics, and continuous app optimization.

Together, these elements **justify the value of our application**: connecting users to affordable, high-quality surplus food while empowering businesses to reduce waste and recover value. It's not just a food app—it's a platform for **sustainable consumption** and **smart savings**.


---

## Implemented Business Questions.

- Type 1: What is the users number for each android version?
- Type 2: At what time of day do most order cancellations occur? - Josue Vega
- Type 3: On which days of the week are users placing the most orders in the app? - Santiago Molina
- Type 2: What are the 5 most ordered products per month?


---

##  Micro-Optimization Strategies

---

## Kotlin

---
## Micro-Optimization 1: Replace `rememberImagePainter` with `AsyncImage`

We originally used `rememberImagePainter`, now deprecated, for image loading in our cards:

```kotlin
val painter = rememberImagePainter(data = imageUrl)
Image(painter = painter, contentDescription = null)
```

This was replaced with `AsyncImage`, which integrates more cleanly with Coil and Compose:

```kotlin
AsyncImage(
    model = ImageRequest.Builder(LocalContext.current)
        .data(imageUrl)
        .size(512) // controlled memory use
        .crossfade(true)
        .build(),
    contentDescription = null,
    modifier = Modifier.fillMaxWidth().height(100.dp)
)
```
---

### Before
![image](https://github.com/user-attachments/assets/a05489b9-c9fa-4341-9fe1-b8f511144333)

### After
![image](https://github.com/user-attachments/assets/ea5691b7-d71a-4eb5-8e30-da4e903be0d1)



## Memory Profiler: Before vs After

| Metric           | Before (`rememberImagePainter`) | After (`AsyncImage`) | Change       |
|------------------|-----------------------------|--------------------|--------------|
| Total memory     | 373.7 MB                    | 380.8 MB           | 🔺 +7.1 MB    |
| Java memory      | 40.6 MB                     | 33.1 MB            | 🔻 -7.5 MB    |
| Native memory    | 183.3 MB                    | 199.3 MB           | 🔺 +16.0 MB   |
| Code segment     | 94.6 MB                     | 95.7 MB            | ➖ Stable     |
| Stack            | 5.1 MB                      | 4.6 MB             | 🔻 Slightly   |
| Others           | 48.8 MB                     | 48.1 MB            | 🔻 Slightly   |

> **Explanation**: Native memory increased slightly because `AsyncImage` (Coil) loads full-resolution images unless `.size(...)` is set. Java heap decreased, showing better managed allocations and fewer temporary objects.

## Micro-Optimization 2: Prevent Recomposition of Entire Cards

### Problem
Toggling a favorite inside a restaurant card caused the entire `Card` Composable to recompose:

```kotlin
var isFavorite by remember { mutableStateOf(false) }
IconButton(onClick = { isFavorite = !isFavorite }) { ... }
```

### Solution
We moved the icon to its own Composable:

```kotlin
@Composable
fun FavoriteIcon(
    isFavorite: Boolean,
    onClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    IconButton(onClick = onClick, modifier = modifier) {
        Icon(
            imageVector = if (isFavorite) Icons.Filled.Favorite else Icons.Outlined.FavoriteBorder,
            contentDescription = null,
            tint = Color.Red
        )
    }
}
```

Now called like this:

```kotlin
FavoriteIcon(
    isFavorite = isFavorite,
    onClick = { ... },
    modifier = Modifier.align(Alignment.TopEnd)
)
```

> Result: Only the `IconButton` recomposes, not the whole card. This reduces frame cost and improves scroll fluidity.

---

## Heap Dump Analysis

### Context

| Image | Description |
|-------|-------------|
| Before (8,395 classes) | Before optimization – high memory usage |
| After (4,854 classes)  | After optimization – reduced heap size |

### Before

![image](https://github.com/user-attachments/assets/b8f4e314-5eb4-41ba-a216-a30376c15124)

### After

![image](https://github.com/user-attachments/assets/63e826ec-3be8-4f16-9af7-185b5a793134)
### Results

| Metric                 | Before         | After          | Change       |
|------------------------|----------------|----------------|--------------|
| Classes loaded         | 8,395          | 4,854          | 🔻 -42%       |
| Instances in heap      | 990,966        | 132,084        | 🔻 -86%       |
| Native Size            | 30.1 MB        | 7.9 MB         | 🔻 -74%       |
| Shallow Heap Size      | 51.2 MB        | 8.0 MB         | 🔻 -84%       |
| Retained Heap Size     | 4.49 MB        | 2.39 MB        | 🔻 -47%       |

### Takeaways

- Massive reduction in memory footprint.
- Better memory reclamation from unused services (e.g., `ConnectivityManager`, `EmojiCompat`).
- Clear evidence of Compose-based structure replacing legacy XML views.

---

## Why did Native memory go up?

This is expected:

- Coil uses **Native memory** for caching/resizing images.
- Using `.size(512)` can mitigate this, but `.Size.ORIGINAL` leads to high memory use.
- Java memory **did drop**, indicating more efficient allocation and GC.

---

## Final Conclusion

| Aspect              | Outcome                  |
|---------------------|--------------------------|
| Java Heap           | ✅ Reduced               |
| Native Heap         | ⚠️ Slightly increased    |
| Classes/Instances   | ✅ Significantly reduced |
| Frame recomposition | ✅ More efficient        |
| User experience     | ✅ Improved              |

Micro-optimizations in Compose focus not just on memory use, but on **smooth recomposition**, **scroll performance**, and **garbage collector pressure**.

---


## Flutter 

---

### Micro Optimization 1
### Profiling Before Optimization

During the application's profiling phase, an inefficient pattern was identified involving the repeated creation of new HTTP client instances. Each time a request was made (`POST`, `GET`), a new TCP socket was opened and then immediately closed after the request was completed. This behavior resulted in frequent socket closures in short intervals (e.g., `SOCKET Closed tcp 6s`, `SOCKET Closed tcp 579 ms`, `SOCKET Closed tcp 371 ms`), indicating that connections were being continuously created and destroyed. This operation is costly and negatively impacts the application's performance, especially when multiple requests occur in rapid succession.

![image](https://github.com/user-attachments/assets/97322cdd-29f0-4177-9198-0c198ec68de4)

### Code Snippets – Before & After

**Why is this a micro-optimization?**  
The improvement occurs at the network and system resource management level. It doesn't change business logic but significantly enhances system efficiency by reducing the overhead of opening and closing sockets.

**Before:**

Restaurant Detail Repository
```dart

import 'package:http/http.dart' as http;
 
Adapter backendServiceAdapter =  BackendServiceAdapterImpl(baseUrl:  'http://34.60.49.32:8000', client: http.Client());

```

Restaurant Repository

```dart

import 'package:http/http.dart' as http;

Adapter backendServiceAdapter =  BackendServiceAdapterImpl(baseUrl:  'http://34.60.49.32:8000', client: http.Client());

```

**After:**

```dart

class BackendServiceAdapterImpl implements BackendServiceAdapter {
  final String baseUrl = 'http://34.60.49.32:8000';
  late final http.Client _client;
  Timer? _connectionCleanupTimer;

  BackendServiceAdapterImpl() : _client = http.Client() {
    // Configurar un timer para cerrar conexiones inactivas después de un tiempo
    _connectionCleanupTimer = Timer.periodic(Duration(minutes: 10), (_) {
      _client.close();
      _client = http.Client();
    });
  }

  @override
  void dispose() {
    _connectionCleanupTimer?.cancel();
    _client.close();
  }


  Future<http.Response> _sendRequest(
      String method,
      String endpoint, {
        Map<String, String>? headers,
        Object? body,
      }) async {
    try {
      final uri = Uri.parse('$baseUrl/$endpoint');
      final requestHeaders = {
        'Content-Type': 'application/json',
        ...?headers,
      };

      switch (method.toLowerCase()) {
        case 'get':
          return await _client.get(uri, headers: requestHeaders);
        case 'post':
          return await _client.post(
            uri,
            headers: requestHeaders,
            body: body != null ? json.encode(body) : null,
          );
        default:
          throw Exception('Unsupported HTTP method');
      }
    } catch (e) {
      print('Request error: $e');
      throw Exception('Network error occurred');
    }
  }

```


In the optimized version, a single reusable instance of `HttpClient` is maintained instead of creating a new one for each request. This avoids unnecessary opening of new TCP sockets and enables more efficient persistent connections through HTTP Keep-Alive.

### Profiling After Optimization

After applying the optimization, profiling showed a significant reduction in TCP socket closures. Previously, each HTTP request triggered a new socket creation and teardown, leading to high latency and system overhead. Now, the application keeps a single instance of the `http.Client`, allowing it to reuse open TCP sockets for multiple requests.

**A new implementation was added in the `BackendServiceAdapterImpl` class** that maintains an open socket for up to 10 minutes using a persistent `http.Client`. Every 10 minutes, a timer triggers a refresh of the client to clean up unused resources and avoid stale connections. This balances performance and resource management.

**Here’s how the new logic works:**

- The `http.Client` is instantiated only once when the adapter is created.
- A `Timer.periodic` runs every 10 minutes to close the existing client and replace it with a new one.
- This ensures that sockets stay open for up to 10 minutes, so if the user makes frequent requests within that window, the app doesn't have to reopen a new TCP connection each time.
- All requests (GET and POST) go through `_sendRequest`, which uses the shared client.

**Why is this a micro-optimization?**  
This doesn’t change the application's logic or UI but drastically improves network performance. Socket reuse leads to lower latency, reduces pressure on the operating system's networking stack, and improves the app’s responsiveness during short bursts of HTTP requests.

As a result, the system scales better under heavy request loads, consumes fewer system resources, and delivers a noticeably smoother user experience.


![image](https://github.com/user-attachments/assets/269a697a-3f16-47be-a505-753b9030803e)

---


### Micro Optimization 2


### Profiling Before Optimization

During the profiling of the Home View page, UI jank was detected—minor frame drops and visual glitches caused by unnecessary widget rebuilds. The root cause was traced to the placement of `ChangeNotifierProvider` inside the `build` method. This led to the `ViewModel` being recreated on every rebuild of the widget tree, even when it wasn't necessary. As a result, listeners were reattached, state was reset, and performance degraded, especially when navigating to or interacting with the home page.

![image](https://github.com/user-attachments/assets/65d6ac2f-23c1-48c4-bb3d-352eae514494)

### Code Snippets – Before & After

**Why is this a micro-optimization?**  
This change doesn’t affect core business logic or visual layout but prevents wasteful rebuilds and improves rendering performance by ensuring that the state management object (`ViewModel`) is preserved across widget rebuilds.

**Before:**

```dart

 @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => HomeViewModel(),
      child: Consumer<HomeViewModel>(
        builder: (context, viewModel, _) {
          return CustomScaffold( ......

```


**After:**

```dart

class HomePageWrapper extends StatelessWidget {
  final int selectedIndex;
  const HomePageWrapper({this.selectedIndex = 0, Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => HomeViewModel(),
      child: HomePage(selectedIndex: selectedIndex),
    );
  }
}

```

In the optimized version, the `ChangeNotifierProvider` is moved outside the `build` method—typically to the top level of the widget hierarchy or to a parent widget. This ensures that the `ViewModel` is instantiated only once, reducing the number of unnecessary object creations and preserving its internal state across builds.

### Profiling After Optimization

After applying this optimization, UI jank disappeared from the Home View. The frame rendering stabilized, as the Flutter engine no longer had to handle redundant state rebuilds. The `ViewModel` is now properly retained across widget rebuilds, leading to improved performance and a smoother user experience.

![image](https://github.com/user-attachments/assets/524f1a43-730c-4398-8173-ab02dd5efffd)


---

## Eventual Connectivity Strategies

### Kotlin

### Recommendations Page

Feature / Screen | Recommendations Page
-- | --
Event Description | The user opens the Recommendations Page, but there is no internet connection at app launch.
System Response | The app automatically loads cached recommend from SharedPreferences. A "We lost internet connection" banner is displayed at the top. The refresh functionality is disabled ed with an informative message.
Possible Antipatterns | #3 Non-informative message (mitigated by clear messaging)
Caching + Retrieving Strategy | Uses SharedPreferences to locally store top recommended restaurants as JSON strings, automatically loads from cache when offline.
Storage Type | Local SharedPreferences 
Stored Data Type | JSON serialized restaurant objects (name, rating, prices, image URL, etc.)
Rationale | Ensures users can always view recommendations regardless of connectivity. SharedPreferences provides fast access to lightweight JSON data while CachedNetworkImage handles image caching independently. This approach maintains app functionality offline while clearly communicating limitations.



Feature / Screen | Recommended Page
-- | --
Event Description | The user is viewing the Recommended Page and loses internet connection while browsing.
System Response | A "No internet connection" banner appears at the top of the screen. The app automatically switches to displaying cached recommendations. Favorite toggle buttons are disabled to prevent network-dependent operations. Refresh functionality shows a message indicating no internet connection.
Possible Antipatterns | #1 Blocked Application (partially - some features disabled), #3 Non-informative message (mitigated)
Caching + Retrieving Strategy | Recommendations are retrieved from local SharedPreferences storage and remain available offline. Real-time connectivity monitoring automatically switches data sources.
Storage Type | Local SharedPreferences (key-value store)
Stored Data Type | JSON serialized restaurant objects with full restaurant details
Rationale | This approach ensures seamless user experience by maintaining content availability while preventing invalid operations. Users can continue browsing cached recommendations offline, and full functionality is restored automatically when connection returns. Clear visual indicators communicate current limitations without blocking core functionality.


Feature / Screen | Recommendations Page
-- | --
Event Description | The user regains internet connection while viewing the Recommended Page.
System Response | The "We lost internet connection" banner disappears automatically. Fresh recommendation data is loaded from the backend API. All functionality is restored including favorite toggles and refresh capability.
Possible Antipatterns | None - seamless transition
Caching + Retrieving Strategy | Automatically switches from cached data to fresh API data when connection is restored. New data is cached in SharedPreferences for future offline use.
Storage Type | Local SharedPreferences + Remote API (Firebase + FastAPI)
Stored Data Type | Fresh restaurant data from backend, cached locally as JSON
Rationale | Real-time connectivity monitoring enables automatic data source switching, providing users with the freshest available data while maintaining offline capabilities. This ensures optimal user experience across all connectivity scenarios.

### Orders Record
Feature / Screen | Orders Page
-- | --
Event Description | The user opens the Orders Page, but there is no internet connection at app launch.
System Response | The app loads the last-persisted ten orders from SharedPreferences. A “We lost internet connection” banner appears at the bottom. All “Cancel” buttons are greyed out to indicate offline mode.
Possible Antipatterns | #1 Blocked Application (disabled controls), #3 Non-informative Message (mitigated by clear banner)
Caching + Retrieving Strategy | Network-first, cache-fallback using SharedPreferences to store up to ten orders as a JSON blob.
Storage Type | Local SharedPreferences
Stored Data Type | JSON-serialized Order objects (id, date, total, status, etc.)
Rationale | Guarantees immediate access to recent orders on cold start without network, while bounding storage growth and clearly communicating offline status.

Feature / Screen | Orders Page
-- | --
Event Description | The user is viewing the Orders Page with an active connection and then loses internet while browsing.
System Response | A “We lost internet connection” banner slides in. The currently displayed orders remain visible (fresh data), but all “Cancel” buttons become disabled. Tapping a disabled button shows a toast “No internet connection.”
Possible Antipatterns | #1 Blocked Application (controls disabled), #3 Non-informative Message (mitigated by explicit toast and banner)
Caching + Retrieving Strategy | Ongoing use of SharedPreferences cache to backfill data if needed; real-time connectivity listener switches button states.
Storage Type | Local SharedPreferences
Stored Data Type | JSON-serialized Order objects
Rationale | Maintains continuity and prevents invalid operations mid-session while signaling connectivity loss.

Feature / Screen | Orders Page
-- | --
Event Description | The user regains internet connection while viewing the Orders Page.
System Response | The “We lost internet connection” banner automatically disappears. The app fetches fresh orders from the backend, refreshes the UI, re-enables “Cancel” buttons, and updates the SharedPreferences cache with the latest ten orders.
Possible Antipatterns | None (seamless transition)
Caching + Retrieving Strategy | Automatic switch from cache to API data on connectivity restoration, with cache updated post-fetch.
Storage Type | Local SharedPreferences + Remote API
Stored Data Type | Fresh Order data and JSON-serialized cache
Rationale | Provides the freshest data when available, preserves offline resilience, and ensures the cache stays up to date for future offline use.


## Flutter

### Order History Page

| Feature / Screen       | Order History Page |
|------------------------|--------------------|
| **Event Description**  | The user attempts to access the Order History page, but there is no internet connection before navigation. |
| **System Response**    | The button to access the Order History page is disabled due to lack of connectivity. A message is shown indicating that the page requires an internet connection. |
| **Possible Antipatterns** | `#1 Blocked Application`, `#3 Non-informative message` |
| **Caching + Retrieving Strategy** | Uses `sqflite` to locally store previous orders, but access to the page is prevented if there's no internet. |
| **Storage Type**       | Local SQLite Database (`sqflite`) |
| **Stored Data Type**   | List of past orders (e.g., JSON or structured order objects) |
| **Rationale**          | While order data is cached locally, some functionality or real-time updates might depend on internet access. Preventing access without a connection avoids potential inconsistencies or user confusion, and ensures the UI remains coherent and intentional. |


| Feature / Screen       | Order History Page |
|------------------------|--------------------|
| **Event Description**  | The user is viewing the Order History page and loses internet connection while inside the page. |
| **System Response**    | A "No Internet Connection" banner is displayed at the top of the screen. The "Cancel Order" button is hidden to prevent interactions requiring connectivity. Previously retrieved orders remain visible through local storage. |
| **Possible Antipatterns** | `#1 Blocked Application`, `#3 Non-informative message` |
| **Caching + Retrieving Strategy** | Orders are retrieved from local SQLite storage (`sqflite`) and remain available offline. |
| **Storage Type**       | Local SQLite Database (`sqflite`) |
| **Stored Data Type**   | List of past orders (e.g., JSON or structured order objects) |
| **Rationale**          | This approach ensures users can continue reviewing past orders offline while preventing invalid actions like canceling without connectivity. It enhances the experience by maintaining context while clearly signaling limitations. |

![image](https://github.com/user-attachments/assets/fc0695d8-37a4-42e8-91a0-9571fa5d16e1)


### Recommended Page

Feature / Screen | Recommended Page
-- | --
Event Description | The user opens the Recommended Page, but there is no internet connection at app launch.
System Response | The app automatically loads cached recommendations from SharedPreferences. A "No internet connection" banner is displayed at the top. The refresh functionality is disabled with an informative message.
Possible Antipatterns | #3 Non-informative message (mitigated by clear messaging)
Caching + Retrieving Strategy | Uses SharedPreferences to locally store top 3 recommended restaurants as JSON strings, automatically loads from cache when offline.
Storage Type | Local SharedPreferences (key-value store)
Stored Data Type | JSON serialized restaurant objects (name, rating, prices, image URL, etc.)
Rationale | Ensures users can always view recommendations regardless of connectivity. SharedPreferences provides fast access to lightweight JSON data while CachedNetworkImage handles image caching independently. This approach maintains app functionality offline while clearly communicating limitations.



Feature / Screen | Recommended Page
-- | --
Event Description | The user is viewing the Recommended Page and loses internet connection while browsing.
System Response | A "No internet connection" banner appears at the top of the screen. The app automatically switches to displaying cached recommendations. Favorite toggle buttons are disabled to prevent network-dependent operations. Refresh functionality shows a message indicating no internet connection.
Possible Antipatterns | #1 Blocked Application (partially - some features disabled), #3 Non-informative message (mitigated)
Caching + Retrieving Strategy | Recommendations are retrieved from local SharedPreferences storage and remain available offline. Real-time connectivity monitoring automatically switches data sources.
Storage Type | Local SharedPreferences (key-value store)
Stored Data Type | JSON serialized restaurant objects with full restaurant details
Rationale | This approach ensures seamless user experience by maintaining content availability while preventing invalid operations. Users can continue browsing cached recommendations offline, and full functionality is restored automatically when connection returns. Clear visual indicators communicate current limitations without blocking core functionality.


Feature / Screen | Recommended Page
-- | --
Event Description | The user regains internet connection while viewing the Recommended Page.
System Response | The "No internet connection" banner disappears automatically. Fresh recommendation data is loaded from the backend API. All functionality is restored including favorite toggles and refresh capability.
Possible Antipatterns | None - seamless transition
Caching + Retrieving Strategy | Automatically switches from cached data to fresh API data when connection is restored. New data is cached in SharedPreferences for future offline use.
Storage Type | Local SharedPreferences + Remote API (Firebase + FastAPI)
Stored Data Type | Fresh restaurant data from backend, cached locally as JSON
Rationale | Real-time connectivity monitoring enables automatic data source switching, providing users with the freshest available data while maintaining offline capabilities. This ensures optimal user experience across all connectivity scenarios.



---

## Local Storage Strategies

###  Kotlin

The app uses Android’s SharedPreferences to implement local storage for the Order History feature. A private preferences file holds a JSON blob of up to five recent orders, enabling instant access to past orders even when offline. This strategy delivers fast startup, reduced network calls, and predictable storage bounds.

SharedPreferences (OrderRepository)
What is saved?
- Up to five most recent Order objects, serialized as a single JSON string.
Why is it saved?
- Offline support: orders remain visible if the user loses connectivity.
- Performance: reduces repeated backend calls on app launch or screen reload.
- Storage control: bounding at five entries prevents unbounded growth on device.

Where is it saved?
- Local: SharedPreferences file named "orders_cache", key "orders_cache_key".

How it works

```kotlin
fun saveOrdersToCache(context: Context, orders: List<Order>) {
    // 1) Open (or create) the private SharedPreferences “orders_cache”
    val sharedPreferences = context.getSharedPreferences("orders_cache", Context.MODE_PRIVATE)

    sharedPreferences.edit() {
        // 2) Serialize only the five most recent orders
        val gson = Gson()
        val json = gson.toJson(orders.take(5))

        // 3) Store JSON under “orders_cache_key” asynchronously
        putString("orders_cache_key", json).apply()
        Log.d("CacheDebug", "Saved Orders JSON: $json")
    }
}
```
1. Open a private SharedPreferences named "orders_cache".
2. Serialize the first five Order objects into JSON via Gson.
3. Commit asynchronously with apply(), avoiding main‐thread blocking.

Reading orders for offline access
```kotlin
fun getOrdersFromCache(context: Context): List<Order> {
    // 1) Open the same “orders_cache” SharedPreferences
    val sharedPreferences = context.getSharedPreferences("orders_cache", Context.MODE_PRIVATE)
    val json = sharedPreferences.getString("orders_cache_key", null)
    Log.d("CacheDebug", "Loaded Orders JSON: $json")

    // 2) Deserialize JSON back into List<Order>, or return empty if none
    return if (json != null) {
        val gson = Gson()
        val type = object : TypeToken<List<Order>>() {}.type
        gson.fromJson(json, type)
    } else {
        emptyList()
    }
}
```
1. Access the saved JSON under "orders_cache_key".
2. Reconstruct the List<Order> via Gson and TypeToken.
3. Fallback to an empty list if no data is present.

###  Flutter

The app uses the `sqflite` plugin to implement local storage for the Order History feature. A SQLite database is created locally on the device to persist order information, allowing the user to access their past orders even when offline. This strategy supports offline access and improves perceived performance by reducing unnecessary network requests.

The table structure for storing order data is as follows:

```dart
await db.execute('''
  CREATE TABLE $_tableName (
    orderId TEXT PRIMARY KEY,
    productId TEXT,
    productName TEXT,
    quantity INTEGER,
    price REAL,
    orderDate TEXT,
    status TEXT,
    statusUpdatedAt TEXT,
    cancelledAt TEXT,
    cancelledBy TEXT
  )
''');

```
Each row in this table represents an individual product within an order. The schema includes:

- orderId: Unique identifier for the order (used as the primary key).

- productId: Identifier of the product.

- productName: Name of the product.

- quantity: Quantity of the product ordered.

- price: Price of the product.

- orderDate: Date when the order was placed.

- status: Current status of the order (e.g., pending, shipped, delivered).

- statusUpdatedAt: Timestamp of the last status update.

- cancelledAt: Timestamp when the order was cancelled (if applicable).

- cancelledBy: Identifier of the user or system that performed the cancellation.

This local caching strategy ensures that order information is available even in offline scenarios and provides a foundation for syncing updates once the internet connection is restored.

#### SharedPreferences (RecommendedRepository)

The `RecommendedRepository` uses Flutter's **SharedPreferences** as a lightweight local cache to persist the top recommended restaurants between app sessions.

**What is saved?**

- **Top recommended restaurants** data (name, rating, prices, image URL, etc) serialized as JSON strings.
- Only textual and numeric data, **images are not stored locally here**, they are loaded via `CachedNetworkImage` which manages its own cache.

**Why is it saved?**

- To allow **fast loading of top recommended restaurants** without needing to call the backend API on every app launch.
- To improve **user experience when offline or with poor network** by showing cached recommendations.
- To reduce **network traffic and backend load** by reusing cached data.

**Where is it saved?**

- **Local:** SharedPreferences — a simple key-value store ideal for small JSON blobs.
- **Remote:** Backend services (Firebase + FastAPI) provide the original data on demand.

 **How It Works**

**Saving top restaurants after fetching from backend:**

```dart
final prefs = await SharedPreferences.getInstance();
final encoded = jsonEncode(top3.map((r) => r.toJson()).toList());
await prefs.setString("top3_recommended", encoded);
```

- Fetch the recommended restaurants from the backend.
- Serialize the top 3 restaurant objects into JSON.
- Store the JSON string under the key `"top3_recommended"`.

**Loading cached top restaurants:**

```dart
final prefs = await SharedPreferences.getInstance();
final jsonString = prefs.getString("top3_recommended");
if (jsonString == null) return [];
final decoded = jsonDecode(jsonString) as List;
return decoded.map((e) => Restaurant.fromJson(e)).toList();
```

- Read the JSON string from SharedPreferences.
- Deserialize it back into a list of `Restaurant` objects.
- Return the cached list for UI consumption.


- `RecommendedViewModel` calls these repository methods to load from cache or fetch fresh data.
- Images are loaded independently with `CachedNetworkImage` by URL, leveraging its own efficient caching system.

---

## Caching Strategies

###  Kotlin
### Caching Orders

In Android, persisting a small set of user orders locally ensures your app remains responsive and usable when the network is unavailable. By serializing your Order objects to JSON with Gson and storing them in SharedPreferences, you get a lightweight cache that’s easy to manage and control—ideal for up to five recent orders.

#### saveOrdersToCache(context, orders)
When order data arrives from the backend, the cache layer serializes up to the first five Order objects into a JSON payload and commits it asynchronously. This non-blocking “write-behind” approach offloads persistence to the background while the app continues rendering.
```kotlin
fun saveOrdersToCache(context: Context, orders: List<Order>) {
    // Obtain private SharedPreferences
    val sharedPreferences = context.getSharedPreferences("orders_cache", Context.MODE_PRIVATE)

    sharedPreferences.edit() {
        // Serialize first five orders to JSON
        val gson = Gson()
        val json = gson.toJson(orders.take(5))

        // Save JSON string under the key "orders_cache_key" asynchronously
        putString("orders_cache_key", json).apply()
        Log.d("CacheDebug", "Saved Orders JSON: $json")
    }
}
```
- Bounded Size: orders.take(5) ensures the cache never grows beyond five entries.
- Asynchronous Commit: Using apply() prevents main-thread blocking.

#### getOrdersFromCache(context)
In offline scenarios, the cache layer performs a “read-through” by loading the last‐persisted JSON blob, deserializing it back into domain models, and returning an empty list if the cache is empty. This function detect no internet connection. It reads the stored JSON (if present), deserializes it back into a List<Order>, and returns an empty list when nothing is cached.

```kotlin
fun getOrdersFromCache(context: Context): List<Order> {
    // 1) Open the same private SharedPreferences
    val sharedPreferences = context.getSharedPreferences("orders_cache", Context.MODE_PRIVATE)
    val json = sharedPreferences.getString("orders_cache_key", null)
    Log.d("CacheDebug", "Loaded Orders JSON: $json")

    // 2) Deserialize JSON to List<Order> or return empty list
    return if (json != null) {
        val gson = Gson()
        val type = object : TypeToken<List<Order>>() {}.type
        gson.fromJson(json, type)
    } else {
        emptyList()
    }
}
```

###  Flutter
#### Caching Images with `CachedNetworkImage`

In Flutter, caching images is critical for improving performance and reducing unnecessary network requests. The `CachedNetworkImage` package makes it easy to load and automatically cache images from the internet, which enhances the user experience—especially in low-connectivity scenarios.

###### `TopRestaurantCard` with Cached Images

The `TopRestaurantCard` widget displays a restaurant image using `CachedNetworkImage`, and adds a visual badge (e.g., "Top #1") and structured UI with product info, prices, and favorite toggling.

```dart
ClipRRect(
  borderRadius: BorderRadius.vertical(top: Radius.circular(15)),
  child: CachedNetworkImage(
    imageUrl: restaurant.imageUrl, // 🔗 Image URL from restaurant model
    height: 150,
    width: double.infinity,
    fit: BoxFit.cover,
    placeholder: (context, url) => Center(child: CircularProgressIndicator()), // ⏳ Loading spinner
    errorWidget: (context, url, error) => Icon(Icons.broken_image), // ❌ Shown if the image fails to load
  ),
),
```


- When the image is loaded for the first time, it is **fetched from the network**.
- The image is then **saved (cached) locally** on disk.
- The next time the same image is needed (same URL), it is **loaded directly from cache**, avoiding extra network usage.
- `CachedNetworkImage` automatically handles:
  - File caching and revalidation
  - Disk space management
  - Placeholder display during loading
  - Fallback in case of network/image error


## Multi-threading Strategies

##  Kotlin

### Multithreading in the Recommendations Screen – FreshLink App

### Context

The `getTopRestaurantsFromVisitsThisMonth` function in the FirebaseServiceAdapter is responsible for retrieving the top-visited restaurants for a specific month from Firestore. This function is executed using `withContext(Dispatchers.IO)`, ensuring that the operation runs in a background thread and does not block the main UI thread.

---

### Implementation

### Asynchronous Data Fetching with Coroutines

```kotlin
suspend fun getTopRestaurantsFromVisitsThisMonth(monthYear: String): Result<List<String>> = withContext(Dispatchers.IO) {
    try {
        val visitsCollection = firestore.collection("restaurant_visits")

        val snapshot = visitsCollection
            .whereGreaterThanOrEqualTo(FieldPath.documentId(), "$monthYear-01")
            .whereLessThanOrEqualTo(FieldPath.documentId(), "$monthYear-31")
            .limit(20)
            .get()
            .await()

        val visitsCount = mutableMapOf<String, Int>()

        for (doc in snapshot.documents) {
            val data = doc.data ?: continue
            for ((key, value) in data) {
                if (key == "last_visited_by") continue
                val count = (value as? Number)?.toInt() ?: 0
                visitsCount[key] = visitsCount.getOrDefault(key, 0) + count
            }
        }

        val topRestaurants = visitsCount.entries
            .sortedByDescending { it.value }
            .take(3)
            .map { it.key }

        Result.success(topRestaurants)
    } catch (e: Exception) {
        Result.failure(e)
    }
}
```

This coroutine ensures the function runs on the IO dispatcher, designed for operations involving disk or network access. The `await()` call suspends the coroutine without blocking the thread until the Firestore query completes.

---

### UI Responsiveness

By offloading this operation to a background thread:
- The main thread remains free to handle user input and render frames.
- No freezing or jank occurs when switching to the recommendations screen.
- It provides a smoother user experience even under slow network conditions.

---

### Lifecycle Awareness

This approach is safe and lifecycle-aware because:
- Coroutines tied to the ViewModel's `viewModelScope` (in the full implementation) are automatically cancelled when the ViewModel is cleared.
- This prevents potential memory leaks or execution of stale operations.

---

### Summary

| Benefit                     | Result                                      |
|----------------------------|---------------------------------------------|
| Non-blocking execution   | UI thread remains smooth and responsive     |
| Optimized threading      | Heavy operations run on `Dispatchers.IO`    |
| Efficient memory usage   | No unnecessary object retention             |
| Clean coroutine usage    | `await()` used properly with suspend        |

This multithreading implementation is a core component of building scalable, responsive, and modern Compose-based Android applications.

##  Flutter

To improve performance and ensure smooth user experience, the app leverages Dart's `Isolate` mechanism to handle compute-intensive tasks such as parsing raw data from the local cache into `OrderModel` instances.

The multi-threading strategy is used specifically when loading order data from the local SQLite cache:

```dart
Future<List<OrderModel>> _parseOrdersInIsolate(List<Map<String, dynamic>> rawData) async {
  final receivePort = ReceivePort();
  await Isolate.spawn(_orderParsingIsolate, [receivePort.sendPort, rawData]);
  final result = await receivePort.first;
  if (result is List<OrderModel>) {
    return result;
  } else {
    print('Error al procesar datos en isolate');
    return [];
  }
}
```

This function spawns a new isolate to process the list of maps returned from the database, offloading the conversion from Map<String, dynamic> to OrderModel. The heavy lifting happens inside the isolate:

```dart
void _orderParsingIsolate(List<dynamic> message) {
  final SendPort sendPort = message[0];
  final List<Map<String, dynamic>> rawData = List<Map<String, dynamic>>.from(message[1]);

  try {
    final List<OrderModel> orders = rawData.map((map) => OrderModel.fromMap(map)).toList();
    sendPort.send(orders);
  } catch (e) {
    print('Error al convertir los datos en OrderModel: $e');
    sendPort.send([]);
  }
}
```

#### Isolate for Parsing Analytics Data (Remote API)
To process large JSON responses from analytics APIs without freezing the UI, the app uses an isolate when parsing the /analytics/most-liked-restaurants response.

**Main Processing Function**
```dart
Future<List<String>> _processInIsolate(String responseBody) async {
  final receivePort = ReceivePort();
  await Isolate.spawn(
    _parseMostLikedRestaurantsIsolate,
    _IsolateData(receivePort.sendPort, responseBody),
  );
  final result = await receivePort.first;
  return result as List<String>;
}
```

- Performance Boost: Parsing data in a separate isolate prevents the UI thread from being blocked, especially on low-end devices or with larger datasets.

- Scalability: As the app scales and handles more data, isolate-based processing ensures responsive interactions.

-  Offline Support: The isolate is used exclusively for processing data from the local cache, making it efficient in offline scenarios.

# Ethics Video

[Ethics Video](https://youtu.be/vq8vBrWsyjg)

