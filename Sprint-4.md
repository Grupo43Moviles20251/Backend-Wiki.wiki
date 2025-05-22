# Sprint 4 - Final Deliverable

<h2>
Contribution from each student
</h2>

   <details>
 <summary><h4>Juan Leonardo Rangel Barrera Contributions:</h4></summary>

### Sprint 4

**In Kotlin**


</details>

<details>
 <summary><h4>Francois Morales Segura Contributions:</h4></summary>

### Sprint 4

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

![image](https://github.com/user-attachments/assets/b21b0742-c223-440d-92c2-a32d8f21c42c)


2. **Recommendations Page**
Displays personalized suggestions based on user preferences and activity, helping users discover new restaurants or products they might like.


---

## Value Proposition

### **What Makes Our Solution Unique?**
Our application transforms food surplus into opportunities by connecting restaurants, bakeries, and supermarkets with consumers looking for high-quality meals at reduced prices. Unlike traditional discount platforms, we **prioritize sustainability, affordability, and real-time access to surplus food**, ensuring that every meal serves a purpose instead of being wasted.

### **Key Differentiators**
- **Sustainability-Driven:** Unlike other food delivery apps, we focus on reducing waste by giving unsold food a second chance, benefiting both businesses and the environment.  
- **Real-Time Availability:** Our app ensures that users access **up-to-date surplus listings**, preventing outdated offers and wasted opportunities.  
- **Smart Cost Savings:** We offer **exclusive meal deals** that provide consumers with fresh, affordable food while allowing businesses to recover revenue from unsold inventory.  
- **Seamless Integration for Restaurants:** Unlike generic food listing apps, our platform integrates effortlessly with **restaurant inventory systems**, making food surplus management automated and efficient.  
- **Community Engagement:** We create a **responsible consumption ecosystem**, where consumers and businesses collaborate to make a positive impact on food sustainability.  

### **How Do the Smart Features Help Me Generate Value?**
Our application leverages **smart technology** to enhance the user experience and maximize value for both consumers and businesses:

- **AI-Driven Demand Forecasting:** Helps restaurants predict which surplus meals will sell best, reducing waste and increasing sales.  
- **Personalized Recommendations:** Users receive tailored food deals based on their preferences, dietary habits, and location.  
- **Dynamic Pricing Optimization:** Our platform adjusts prices in real-time to ensure unsold food is sold efficiently at the best possible price.  
- **Automated Notifications & Alerts:** Users are instantly notified when new food deals become available nearby, helping them act quickly.  

These **smart features** not only streamline the food surplus management process but also create **higher engagement, better savings, and increased profitability**.

### **How Do the CAS (Cloud, Analytics, Security) Features Help Me Generate Value?**
Our platform is built on **Cloud, Analytics, and Security (CAS) features** to provide a seamless and reliable experience:

- **Cloud-Based Scalability:** The system adapts dynamically to traffic surges, ensuring smooth performance even during peak hours.  
- **Advanced Analytics & Insights:** Businesses receive detailed reports on food sales, waste reduction, and customer behavior to improve decision-making.  
- **Secure Transactions:** End-to-end encryption and **secure payment gateways** guarantee that user data and transactions remain protected.  
- **Compliance with Data Privacy Regulations:** Our platform adheres to strict security standards, ensuring user information remains confidential.  

By integrating **CAS features**, we provide a **scalable, data-driven, and highly secure** platform that maximizes efficiency, reduces risk, and enhances the overall user experience.

### **Why Choose Our Solution Over Others?**
Most food apps focus on regular deliveries or last-minute discounts, but **our solution is purpose-driven**—we tackle **food waste, financial loss, and sustainability** all at once.  
- Businesses **minimize losses** and improve inventory control.  
- Consumers **save money** on high-quality food.  
- The **environment benefits** from a significant reduction in food waste.  

By choosing our platform, users are not just saving money—they are joining a **movement for responsible food consumption.**

### Justification
- **Implemented Features**: Recommendation system, Login Page, Sign Up Page, Forgot Password Page, Map Page, Order History Page, Search Page, Edit Profile Page etc..
- **Business Questions**: Which restaurants are most liked? Which app features are used the least by users?, Which features have shown a consistent increase in usage over the past three months?, What is the average time a user spends browsing food offers in the app?, Which moments and screens in the app do users spend the most time on, and how can they be optimized to enhance both user experience and monetization opportunities?
- **Revenue Model**: Freemium + Ads + Affiliates
- **Collected Data**: User preferences, favorites, interactions, connectivity logs ...

---

## Implemented Business Questions.

- Type 2: At what time of day do most order cancellations occur? - Josue Vega
- 
- 
- 

---

##  Micro-Optimization Strategies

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

#### Login Screen

| Feature / Screen       | Log In Screen |
|------------------------|----------------|
| **Event Description**  |  |
| **System Response**    |   |
| **Possible Antipatterns** |  |
| **Caching + Retrieving Strategy** | |
| **Storage Type**       |  |
| **Stored Data Type**   |  |
| **Rationale**          |  |

| Feature / Screen       | Log In Screen |
|------------------------|----------------|
| **Event Description**  | |
| **System Response**    |   |
| **Possible Antipatterns** |  |
| **Caching + Retrieving Strategy** |  |
| **Storage Type**       |  |
| **Stored Data Type**   |  |
| **Rationale**          |  |


## Flutter

### Order History Page

## Flutter

### Order History Page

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


---

## Local Storage Strategies

###  Kotlin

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


---

## Caching Strategies

###  Kotlin

###  Flutter

---

## Multi-threading Strategies

###  Kotlin

###  Flutter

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

- Performance Boost: Parsing data in a separate isolate prevents the UI thread from being blocked, especially on low-end devices or with larger datasets.

- Scalability: As the app scales and handles more data, isolate-based processing ensures responsive interactions.

-  Offline Support: The isolate is used exclusively for processing data from the local cache, making it efficient in offline scenarios.



