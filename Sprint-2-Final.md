# 📌 Sprint 2 - Deliverables  

Welcome! Here you will find all the deliverables for **Sprint 2**, organized clearly. ✅  

## Edited BQ's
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

### MS6


### MS7
 

### Sprint 2
 
</details>

<details>
 <summary><h3>Josue Vega Contributions:</h3></summary>

### MS5

### MS6



### MS7
 

### Sprint 2
 
</details>

<details>
 <summary><h3> Santiago Molina Contributions:</h3></summary>

### MS5

### MS6



### MS7
 

### Sprint 2
 
</details>

</details>

# Implemented Business Questions.


**Type 3: Which app features are used the least by users?**
> This is a type 3 question because it focuses on feature adoption and user engagement by identifying which app features are used the least. This information is valuable for product managers and designers to decide whether to improve, promote, or remove underutilized features, ensuring the app remains relevant and efficient.

**Type 3: Which features have shown a consistent increase in usage over the past three months?**
> This is a type 3 question because it focuses on feature adoption trends by identifying which app features have shown a consistent increase in usage over the past three months. This insight helps product teams understand user preferences, prioritize feature improvements, and allocate resources effectively to enhance engagement and retention.

**Type 2: What is the average time a user spends browsing food offers in the app?**
>This is a Type 2 question because it focuses on improving the direct user experience by measuring the time users spend browsing food offers in the app. This information is valuable for product managers and designers to understand user engagement and identify whether users are exploring enough offers. It helps in determining whether the app’s user interface, offer visibility, or other aspects need to be enhanced to increase time spent on food-related content, ultimately driving user satisfaction and engagement.



# Analytics Pipeline

## Description (For each bq)

# Architectural Design



## Domain Model

## Firebase collections
![image](https://github.com/user-attachments/assets/3327146c-ec41-4fd2-8a0f-18122e2db2b1)
In this schema, we maintain the core domain concepts while leveraging the flexibility of NoSQL databases to optimize data retrieval and minimize query complexity. The User collection stores user-specific information independently, as it does not impact other collections. This separation ensures efficient user data management without unnecessary dependencies.

The Restaurant collection embeds a list of products offered by each restaurant, allowing for quick querying without requiring multiple joins or additional queries. Each restaurant entry contains relevant details such as address, location coordinates, and ratings, ensuring fast access to restaurant information.

The feature_usage collection captures user interactions with different app screens, storing usage frequency for various features. By structuring this as a separate collection, we can analyze feature adoption trends and optimize user experience based on engagement metrics.

The screen_times collection records detailed user activity by tracking session durations and screen interactions. This approach enables performance monitoring and user behavior analysis without affecting the primary collections.

By structuring the data this way, we take advantage of NoSQL’s ability to handle embedded structures, lists, and maps, improving query efficiency and reducing redundancy. This schema ensures optimized data retrieval while maintaining flexibility for future enhancements.

## Deployment Diagram

## Components Diagram
### Kotlin

![image](https://github.com/user-attachments/assets/4b9f9da2-7b5a-4195-ad61-59a03e91e9bf)
> The Data Layer (Model) is composed of repositories and data sources. Repositories act as intermediaries, determining the appropriate data source (such as a database or API) to fulfill requests from the ViewModel. Once the data sources retrieve the required information, it flows back through the repositories to the ViewModel and, finally, to the UI layer. This structured separation enhances code maintainability, promotes clarity, and ensures a well-organized data flow across the application.



### Flutter/Dart

## Patterns
### Kotlin
### Flutter/Dart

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

