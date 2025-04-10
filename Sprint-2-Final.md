# 📌 Sprint 2 - Deliverables  

Welcome! Here you will find all the deliverables for **Sprint 2**, organized clearly. ✅  

## Edited BQ's from sprint 1
**Type 2: Are all the nearby restaurants displayed when users open the map and allow GPS access?**
> This is a type 2 question because it focuses on user experience and location-based services by determining whether all nearby restaurants are displayed when users open the map and allow GPS access. This insight helps improve data accuracy and ensures users receive relevant recommendations based on their location.
> This is a corrected business question because we find out that some of our previous Type 2 BQs do not satisfy their own meaning as direct user experience questions.

<details>
 <summary><h1>Contributions</h1></summary>
   <details>
 <summary><h3>Juan Leonardo Rangel Barrera Contributions:</h3></summary>

### MS5
- Including material design components  
- Prototyping of login screen, sign-up screen and forgot password screen.  
- Prototyping of navigation across these screens  
- Prototype integration of styles and colors  

### MS6
- Color Palette  
- Fonts  

### MS7
- Enhancement of the value proposal.  

### Sprint 2
- Setup of Firebase services.  
- Setup of base Kotlin project.  
- Setup of base backend.  
- Implementation of login, register, profile, and location screens in the Kotlin app with their features.  
- Development of Kotlin app components diagram.  
- Development of own business question in pipeline diagram and API.  
- Description of patterns used in the Kotlin app.  
- Participation in ethics video.  
</details>

<details>
 <summary><h3>Francois Morales Segura Contributions:</h3></summary>

### MS5
- Prototyping of home screen
- Prototyping of search screen

### MS6
- Prototype Logos
- Prototype Icons
- Prototype Image
- Icon Style
- Functional Purpose

### MS7
- Enhancement of the value proposal.  

### Sprint 2
- Development of the home screen
- Development of the search screen
- Deployment of the application on GCP
- Deployment of the analytics engine on GCP
- Setup of the analytics engine for data processing and visualization
- Implementation of BQ #10 type 2
- Backend development for the home screen
- Backend development for the search screen
- Restaurant filtering by name, type, and product for an optimized search experience
- Participation in ethics video. 
 
</details>

<details>
 <summary><h3>Josue Vega Contributions:</h3></summary>

### MS5

- Prototyping of profile screen
- Prototyping of favorite restaurants screen

### MS6

- Icon Styling in the UI

### MS7

- Navigational Patterns

### Sprint 2

- Development of the sign up screen
- Development of the log in screen
- Development of the forgot password screen
- Development of the map screen
- Implementation of BQ #13 type 5
- Backend development for the sign up screen
- Backend development for the log in screen
- Backend development for the map screen
- Components diagram
- Domain model
- Participation in ethics video

 
</details>

<details>
 <summary><h3> Santiago Molina Contributions:</h3></summary>

### MS5
- Prototyping of Map Page
### MS6
- Functional Purpose


### MS7
- Enhancement of the value proposal. 

### Sprint 2

- Backend development for the home screen FLUTTER
- Backend development for the search screen FLUTTER
- Development of the home screen FLUTTER
- Development of the search screen FLUTTER
- Analytic Pipeline Diagram and description.
- Implementation of BQ #3 type 2
- Description of patterns used in the Flutter app.  
- Participation in ethics video.  
 
</details>

</details>

# Implemented Business Questions.


**Type 3: Which app features are used the least by users?**
> This is a type 3 question because it focuses on feature adoption and user engagement by identifying which app features are used the least. This information is valuable for product managers and designers to decide whether to improve, promote, or remove underutilized features, ensuring the app remains relevant and efficient.

**Type 3: Which features have shown a consistent increase in usage over the past three months?**
> This is a type 3 question because it focuses on feature adoption trends by identifying which app features have shown a consistent increase in usage over the past three months. This insight helps product teams understand user preferences, prioritize feature improvements, and allocate resources effectively to enhance engagement and retention.

**Type 2: What is the average time a user spends browsing food offers in the app?**
>This is a Type 2 question because it focuses on improving the direct user experience by measuring the time users spend browsing food offers in the app. This information is valuable for product managers and designers to understand user engagement and identify whether users are exploring enough offers. It helps in determining whether the app’s user interface, offer visibility, or other aspects need to be enhanced to increase time spent on food-related content, ultimately driving user satisfaction and engagement.

**Type 3: Which moments and screens in the app do users spend the most time on, and how can they be optimized to enhance both user experience and monetization opportunities?**  
> This is a type 3 question because it focuses on user behavior and engagement by identifying the moments and screens where users spend the most time. Understanding these high-engagement areas allows product managers and designers to optimize the user experience, improve retention, and strategically integrate monetization opportunities without disrupting the flow. This ensures the app remains user-friendly while maximizing revenue potential.


# Analytics Pipeline
![MotorAnalítica1 drawio](https://github.com/user-attachments/assets/a67df178-000c-4ecc-9fab-884ae2cfdbaa)


## Analytics Pipeline Overview

The following diagram represents a structured process for collecting, analyzing, and presenting app data, primarily focused on answering business questions related to user behavior, app performance, and app features. The pipeline is composed of the following steps:

1. **Data Source**:  
   This layer gathers unstructured data from user interactions within the app. It focuses on key questions like which screens users spend the least time on, the most popular features, navigation paths, and the root causes of app crashes. This raw data forms the foundation for deeper analysis of user behavior, app performance, and user preferences.

2. **Ingestion**:  
   The data ingestion process detects and logs user activity, such as lifecycle events, button presses, and navigation within the app using technologies like Kotlin or Dart. This stage measures which app features are being used, identifies errors leading to crashes, and monitors user searches and location data when they interact with restaurant features.

3. **Integration**:  
   Collected data is mapped to Firebase collections by aligning app interactions with structured fields. This is then sent as JSON-formatted data to an API for further processing, ensuring consistent and structured storage of the app’s interaction data.

4. **Storage**:  
   Firebase Firestore (NoSQL) stores various data types, including screen-time events, feature interactions, restaurant searches, user preferences, and navigation paths. Firebase Crashlytics also logs app crashes to track and analyze stability issues, helping diagnose and prevent unexpected crashes.

5. **Data Computation**:  
   Using Python, Pandas, and FastAPI, the data is processed to extract insights such as trends in restaurant searches, the frequency of crashes, and the most common navigation paths. This computation provides valuable information to refine app performance and enhance the user experience.

6. **Presentation**:  
   Power BI is used to present the insights through various visualizations, such as bar graphs for user time spent on screens, pie charts for feature usage, Sankey diagrams for navigation paths, and notifications for relevant restaurant matches. These visual aids allow the team to quickly interpret the data and act on the insights, improving app performance and personalization for users.

This pipeline offers a detailed understanding of how users interact with the app, identifies pain points like crashes, and delivers tailored insights to improve both user experience and app stability.

## Description (For each bq)



### Type 2: What is the average time a user spends browsing food offers in the app?

To answer this question, the first layer involves capturing user interactions within the app, where raw data is collected based on actions such as navigating to the homepage or search page, and browsing through food offers. By tracking the entry and exit timestamps of each screen visit, we measure the duration a user spends on these pages. This data is then ingested and stored, allowing us to calculate the average time users spend on food-related screens, which helps in understanding user engagement and enhancing app performance.

During the integration step, we collect interaction data for specific screens like the homepage and search page, and we log the relevant fields such as `screen_name` (the name of the page), `duration` (the time spent on the page), and `timestamp` (when the interaction occurs). This data is then transferred to the Firestore database and stored in the `screen_times` collection. 

For data processing, we utilize FastAPI to retrieve and compute the average time spent on each screen. This involves filtering the data to focus only on the homepage and search page, summing up the total time spent on these pages by all users, and calculating the average.

#### Steps to Implement:
1. Retrieve the `screen_times` collection from the database.
2. Convert all entries into Python dictionaries.
3. Filter the data to include only interactions with the HomePage and SearchPage.
4. Calculate the total duration spent on each screen.
5. Compute the average time spent by users on these screens.

This processed data can be used to optimize the user experience and identify potential areas where the app can be improved for higher engagement and retention.

### Type 3: Which app features are used the least by users?

To answer this question, the first step is to capture how often users interact with each feature of the app. This is done by incrementing usage counters each time a user opens a specific screen. These counters are stored daily in the feature_usage collection in Firestore, where each document corresponds to a specific date and contains fields such as HomeScreen, LoginScreen, ProfileScreen, etc.

During the integration step, each time a user interacts with a screen, the app updates the corresponding field in the feature_usage collection. The fields logged include the name of the screen and a usage counter, along with a last_used_by field to track the latest user interaction.

For data processing, we use FastAPI to query the database and analyze feature usage over a selected time frame. By aggregating the usage counts, we can determine which features are used the least, helping the product team decide whether to improve, promote, or remove these features.

#### Steps to Implement:
1.	Retrieve all documents from the feature_usage collection for the desired date range.
2.	Convert each document into a dictionary.
3.	Sum the usage counts for each screen across all documents.
4.	Sort features by usage count in ascending order.
5.	Identify and report the least used features.

This processed data helps product designers and developers focus on improving underutilized parts of the app, ensuring resources are invested in features that bring value to users.


### Type 3: Which features have shown a consistent increase in usage over the past three months?

To answer this question, we analyze historical usage data stored in the feature_usage collection. Each document corresponds to a date and records the number of times each feature was used on that day. By analyzing these trends over time, we can identify which features are gaining popularity.

In the integration step, daily logs are created automatically, with each document containing fields like HomeScreen, SearchScreen, ProfileScreen, and so on. This setup provides a time series of usage data for each screen.

For data analysis, we retrieve data from the last three months and group it by week or month to identify long-term trends. Using this grouped data, we calculate the usage growth for each feature and identify those with a consistent upward trend.

#### Steps to Implement:
1.	Retrieve all documents from the feature_usage collection over the last three months.
2.	Convert the documents into time-series data grouped by screen and date.
3.	Aggregate usage counts by weekly or monthly intervals.
4.	Analyze usage trends and calculate growth rates for each feature.
5.	Identify features with consistent growth in usage over time.

This analysis provides insight into which features are becoming more relevant to users, allowing the product team to prioritize enhancements and invest in areas that drive user engagement.

### Type 3: What are the moments and screens in the app where users spend the most time on, and how can they be optimized to enhance both user experience and monetization opportunities?  

To answer this question, the first layer involves capturing user interactions within the app, where raw data is collected based on navigation events. This includes tracking when users enter and exit specific screens, allowing us to measure the time spent on each page. By analyzing these patterns, we can identify high-engagement areas and optimize them for better user experience and monetization.  

During the integration step, we track interactions across various screens and log key fields such as `screen_name` (the name of the page), `duración ` (when the user enters the screen). This data is then transferred to Firestore and stored in the `screenpages` collection for further processing.  

For data analysis, we use FastAPI to retrieve and compute user engagement metrics. This involves aggregating the total time users spend on each screen, identifying the most visited pages, and analyzing retention patterns. By understanding these trends, we can make informed decisions on UI improvements, feature enhancements, and ad placements.  

#### Steps to Implement:  
1. Retrieve the `screenpages` collection from the database.  
2. Convert all entries into Python dictionaries.  
3. Calculate the duration of each screen visit using `duration `.  
4. Aggregate total time spent on each screen Per hour of the day and identify high-engagement areas.  
5. Use insights to optimize screen layouts, improve navigation, and enhance monetization strategies.  

This processed data provides valuable insights into user behavior, allowing us to refine the app’s design for better usability and strategically place monetization elements where users are most engaged.  

# Architectural Design



## Domain Model

![Clase UML (1)](https://github.com/user-attachments/assets/5650a3b2-9847-453b-a63a-60e2917debe6)

A UML class diagram illustrates our no-foodwaste system with interconnected entities. The Restaurant class contains attributes including address, description, imageUrl, latitude, longitude, name, and an array of products. Each restaurant maintains a one-to-many relationship with products.
The Product class features attributes such as amount, available status, discountPrice, productId, and productName. Products are connected to restaurants (with many products belonging to a single restaurant) and to order items (where one product can appear in multiple order items).
The User class includes attributes for address, available status, discountPrice, productId, and productName. Users can place multiple orders, establishing a one-to-many relationship with the Order class.
The Order class contains attributes for amount, available status, discountPrice, productId, and productName. Orders are connected to users (with many orders belonging to one user) and can contain multiple order items.
The OrderItem class includes attributes for amount, available status, discountPrice, productId, and productName. Order items serve as the connection between orders and products, with many order items belonging to one order and many order items potentially referencing a single product.

## Firebase collections
![image](https://github.com/user-attachments/assets/3327146c-ec41-4fd2-8a0f-18122e2db2b1)
In this schema, we maintain the core domain concepts while leveraging the flexibility of NoSQL databases to optimize data retrieval and minimize query complexity. The User collection stores user-specific information independently, as it does not impact other collections. This separation ensures efficient user data management without unnecessary dependencies.

The Restaurant collection embeds a list of products offered by each restaurant, allowing for quick querying without requiring multiple joins or additional queries. Each restaurant entry contains relevant details such as address, location coordinates, and ratings, ensuring fast access to restaurant information.

The feature_usage collection captures user interactions with different app screens, storing usage frequency for various features. By structuring this as a separate collection, we can analyze feature adoption trends and optimize user experience based on engagement metrics.

The screen_times collection records detailed user activity by tracking session durations and screen interactions. This approach enables performance monitoring and user behavior analysis without affecting the primary collections.

By structuring the data this way, we take advantage of NoSQL’s ability to handle embedded structures, lists, and maps, improving query efficiency and reducing redundancy. This schema ensures optimized data retrieval while maintaining flexibility for future enhancements.

## Deployment Diagram
![image](https://github.com/user-attachments/assets/d9693c34-d31d-4323-87fc-a112fb6488b5)
This deployment model represents the system’s architecture, illustrating how different components interact across user devices, cloud services, and external APIs to ensure a seamless user experience. It is structured into three main environments: the user device running the Freshlink application, the cloud-based backend server, and an analytics dashboard running on another user device.

The Freshlink application operates on a client workstation (user device) and follows the MVVM (Model-View-ViewModel) architecture. The UI (Screen) component provides the interface that users interact with, while the ViewModel handles the business logic and facilitates communication between the UI and the Model, which is responsible for data management. The application connects to Google Maps via HTTPS to retrieve location-based data and interacts with Firebase via TCP/IP for authentication, data storage, and real-time updates.

The backend server is hosted in a gcp environment (E2 MICRO) and runs using FastAPI. It consists of two execution environments: Main, which handles the core application logic, and Analytics, which processes user interaction data. The backend server communicates with Firebase via TCP/IP, ensuring seamless data exchange and real-time updates. This cloud-based infrastructure enables efficient request processing, data storage, and system scalability.

Additionally, a second client workstation is used for data analytics and runs Power BI. This environment retrieves data from the Analytics module of the cloud server using HTTP, allowing for the visualization and analysis of user behavior, feature usage, and system performance metrics. By leveraging Power BI, stakeholders can gain valuable insights into user engagement and application efficiency.

The overall architecture efficiently distributes tasks across different environments, ensuring that data processing, storage, and retrieval are optimized. The use of cloud computing and real-time databases enhances scalability and responsiveness, while the integration of external APIs like Google Maps improves the user experience. We believe this structure promotes a clean separation of concerns, enabling maintainability, system efficiency, and real-time data-driven decision-making.

## Components Diagram
### Kotlin

<img width="1026" alt="image" src="https://github.com/user-attachments/assets/c6221054-95e0-443f-a81b-557d5677c82c" />
In the previous diagram, we can see the different components developed in the Kotlin app. The diagram portrays the interactions among the three principal developed elements: views (blue), view models (yellow), and repositories (cyan). Additionally, it highlights the data sources (purple) which the repositories interact with to provide data to the application.

The architecture follows the MVVM pattern (Model-View-ViewModel), where:

1. Views (blue) represent the UI elements and screens that the users interact with. These include the login screen, home screen, profile screen, and other screens that guide the user through the app’s functionalities. The NavGraph manages navigation between these screens.

2. ViewModels (yellow) handle the business logic and UI-related data for each view. They expose methods to be used by the views and are responsible for maintaining the state of the UI. ViewModels receive data from repositories and update the views accordingly.

3. Repositories (cyan) act as an abstraction layer between the data sources and the ViewModels. They expose methods that interact with backend services, databases, or local storage. Repositories ensure data consistency and offer well-defined methods to access data.

Data Sources (purple) provide the actual implementation for data storage and retrieval. They include connections to Firebase Firestore, Firebase Auth, and Fused Location Provider for location services.

The app architecture separates concerns by clearly defining each component’s responsibilities, allowing for scalability and modularity. The use of repositories ensures that data sources can be changed without affecting the higher layers, while ViewModels encapsulate the business logic and communicate with views. This makes the codebase maintainable and allows new features to be added with minimal impact on existing components.

The architectural pattern used, MVVM, is particularly suitable for the reactive nature of Kotlin apps, where data changes are efficiently propagated to the UI using state management techniques. Additionally, dependency injection is used to manage references and facilitate testing.

![image](https://github.com/user-attachments/assets/4b9f9da2-7b5a-4195-ad61-59a03e91e9bf)
> The Data Layer (Model) is composed of repositories and data sources. Repositories act as intermediaries, determining the appropriate data source (such as a database or API) to fulfill requests from the ViewModel. Once the data sources retrieve the required information, it flows back through the repositories to the ViewModel and, finally, to the UI layer. This structured separation enhances code maintainability, promotes clarity, and ensures a well-organized data flow across the application.



### Flutter/Dart
The application follows the MVVM (Model-View-ViewModel) architecture, organizing the codebase into three layers: View, ViewModel, and Model. The View layer handles UI rendering and user interactions, with screens like HomePage, LoginPage, SignUpPage, ForgotPasswordPage, and MapPage. Each screen is associated with a dedicated ViewModel, such as AuthViewModel, MapViewModel, SearchViewModel, and HomeViewModel, which manage business logic, process data, and update the View. The ViewModel communicates with repositories (e.g., AuthRepository, RestaurantRepository) to fetch or update data, ensuring modularity and testability.

The Model layer manages data interactions with external sources like Firebase for authentication and real-time data, local sensors for device-specific data (e.g., GPS), and APIs for external data retrieval. This separation of concerns ensures maintainability, scalability, and flexibility. The View observes ViewModel state changes reactively, keeping the UI updated. For example, in the LoginPage, user input triggers the AuthViewModel to validate credentials via AuthRepository, which interacts with Firebase. The ViewModel processes the response and updates the View accordingly.

This architecture promotes modularity, reusability, and testability, allowing new features to be added without disrupting existing functionality. Reactive programming ensures efficient data flow and a smooth user experience.


![image](https://github.com/user-attachments/assets/dce27ce7-c418-427a-8a21-c05a70363d51)
![image](https://github.com/user-attachments/assets/4b9f9da2-7b5a-4195-ad61-59a03e91e9bf)


## Patterns

## Kotlin

### Repository
![image](https://github.com/user-attachments/assets/63aecbd6-298f-407a-ba50-b51138319c1f)
The Repository Pattern is a software design pattern that abstracts the data access layer, enabling a clear separation between business logic and data retrieval from different sources, such as databases, web services, or APIs. This pattern is structured into three fundamental layers:

**Function In the viewModel called by the Screen.**

```kotlin
private fun loadNearbyRestaurants() {
        viewModelScope.launch {
            val data = repository.getAllRestaurants()
            Log.d("UbicationViewModel", " Restaurantes obtenidos: ${data.size}")
            _restaurants.value = data
        }
    }
```


```kotlin
class RestaurantRepository @Inject constructor(
    private val firestore: FirebaseFirestore
) {
    suspend fun getAllRestaurants(): List<Restaurant> {
        return try {
            val snapshot = firestore.collection("retaurants").get().await() 
            val list = snapshot.documents.mapNotNull { it.toObject(Restaurant::class.java) }
            list
        } catch (e: Exception) {
            emptyList()
        }
    }
}
```

### MVVM
#### Model
The MVVM (Model-View-ViewModel) pattern is designed to separate concerns within an application, enhancing modularity, testability, and maintainability. Its structured approach makes it a popular choice for modern Android development.

```kotlin
data class Restaurant(
    val name: String,
    val imageUrl: String,
    val description: String,
    val latitude: Double,
    val longitude: Double,
    val address: String,
    val products: List<Product>,
    val rating: Double,
    val type: Int
)
```

#### View
The Screen is responsible for rendering the UI and capturing user interactions. It observes changes in the ViewModel and updates the UI accordingly.

```kotlin
@Composable
fun HomeScreen(
    navController: NavController,
    viewModel: HomeViewModel
) {
   PlaceholderRestaurantCard(
                        placeName = restaurant.name,
                        productName = restaurant.products[0].productName,
                        originalPrice = restaurant.products[0].originalPrice.toInt(),
                        discountPrice = restaurant.products[0].discountPrice.toInt(),
                        rating = restaurant.rating,
                        image = restaurant.imageUrl
                    )
                }
}
```

#### ViewModel
The ViewModel serves as an intermediary between the View and the Model, managing UI logic, transforming data, and presenting it to the View while ensuring lifecycle awareness.

```kotlin
class HomeViewModel : ViewModel() {

    init {
        getRestaurants()
    }

    fun getRestaurants() {
        println("Llamando a getRestaurants")
        viewModelScope.launch {
            repository.getRestaurants { restaurants, error ->
                if (restaurants != null) {
                    _restaurants.value = restaurants
                    println("Lista de restaurantes cargada correctamente: $restaurants")

                } else {
                    _errorMessage.value = error
                }
            }
        }
    }
}
```

#### Singleton


The RepositoryModule is a Dagger Hilt module responsible for providing dependencies related to the RestaurantRepository. It is annotated with @Module to indicate that it provides dependencies and @InstallIn(SingletonComponent::class) to ensure that these dependencies persist throughout the application’s lifecycle.

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object RepositoryModule {

    @Provides
    @Singleton
    fun provideRestaurantRepository(
        firestore: FirebaseFirestore
    ): RestaurantRepository {
        return RestaurantRepository(firestore)
    }
}
```


### Flutter/Dart
### Repository
![image](https://github.com/user-attachments/assets/63aecbd6-298f-407a-ba50-b51138319c1f)
The Repository Pattern is a software design pattern that abstracts the data access layer, enabling a clear separation between business logic and data retrieval from different sources, such as databases, web services, or APIs. This pattern is structured into three fundamental layers:

**Function In the viewModel called by the Screen.**


```dart
class RestaurantRepository {
  final String apiUrl = "http://192.168.0.134:8000/restaurants"; // URL del backend
  
  Future<List<Restaurant>> fetchRestaurants() async {
    try {
      var response = await http.get(Uri.parse(apiUrl));

      if (response.statusCode == 200) {
        List<dynamic> jsonList = json.decode(response.body);
        return jsonList.map((json) => Restaurant.fromJson(json)).toList();
      } else {
        throw Exception("Error al obtener restaurantes.");
      }
    } catch (e) {
      print("Error en fetchRestaurants: $e");
      return [];
    }
  }
}

```

### MVVM
#### Model
The MVVM (Model-View-ViewModel) pattern is designed to separate concerns within an application, enhancing modularity, testability, and maintainability. Its structured approach makes it a popular choice for modern Android development.

```dart
class Restaurant {
  final String name;
  final String imageUrl;
  final String description;
  final double latitude;
  final double longitude;
  final String address;
  final List<Product> products;
  final double rating;
  final int type;
```

#### View
The Screen is responsible for rendering the UI and capturing user interactions. It observes changes in the ViewModel and updates the UI accordingly.

```dart
ChangeNotifierProvider(
  create: (_) => HomeViewModel()..loadRestaurants(), // Llamada al ViewModel y carga de restaurantes
  child: Consumer<HomeViewModel>(
    builder: (context, viewModel, child) {
      return CustomScaffold(
        body: viewModel.isLoading
            ? Center(child: CircularProgressIndicator()) // Indicador de carga
            : ListView.builder(
                itemCount: viewModel.restaurants.length, // Muestra el número de restaurantes obtenidos
                itemBuilder: (context, index) {
                  Restaurant restaurant = viewModel.restaurants[index]; // Toma el restaurante del modelo
                  return _buildRestaurantCard(restaurant); // Muestra el restaurante en una tarjeta
                },
              ),
        selectedIndex: selectedIndex, // Establece el índice seleccionado
      );
    },
  ),
);

```

#### ViewModel
The ViewModel serves as an intermediary between the View and the Model, managing UI logic, transforming data, and presenting it to the View while ensuring lifecycle awareness.

```kotlin
class HomeViewModel extends ChangeNotifier {
  final RestaurantRepository _restaurantRepository = RestaurantRepository();
  List<Restaurant> restaurants = [];
  bool isLoading = true;

  Future<void> loadRestaurants() async {
    isLoading = true;
    notifyListeners();
    
    restaurants = await _restaurantRepository.fetchRestaurants();
    
    isLoading = false;
    notifyListeners();
  }
}

```
# Implemented Features

## 1. Functionality that uses at least one sensor in the phone
> In our map screen we implemented a feature that allows user to use a google map implementation using user current location thanks to the GPS sensor built in phones.


## 2. Functionality that answers type 2 questions
> In our map screen we implemented a feature that responds to **(Type 2: Are all the nearby restaurants displayed when users open the map and allow GPS access?)** BQ. This map shows all the restaurants nearby to the user location. The map shows with markers all the restaurants and are clickable to see more info about the place.

## 3. Functionality that is context aware
> Because both sub teams have 2 members, we preferred to choose the 1 (Functionality with sensor). before 3.

## 4. Functionality that is considered as a smart feature
> In our map screen when the users click in some near restaurant they have a button that gives them instructions to go to that place redirecting to google maps. 
 
## 5. Functionality that allows users authentication
> For this feature we implemented a sign in, register and forgot password in our app with the integration of firebase Auth.

## 6. Functionality that uses external services
> For this functionality's we implemented some external services. For example; we use Firebase storage in order to save the collections about the restaurants, persists the users and saving the analytics. Another example is the google maps API who allows us to use their map in the LocationScreen

# Ethics Video

[Ethics Video](https://youtu.be/Gc33eMKC4ks)


# DashBoard
![image](https://github.com/user-attachments/assets/4d9e9002-03aa-41a6-8223-76b08f352885)

