# CODE:

* [Flutter](https://github.com/ISIS3510Team35/FlutterTeam)
* [Kotlin](https://github.com/ISIS3510Team35/KotlinTeam)


***


## **1. Business questions (BQs).**

### Type 2

#### What are the restaurants that offer promotions or discounts on the day?

- **Importance for the App:** When the user is searching for new dining places on a tight budget, having access to various discounts and daily deals is beneficial for their knowledge.

- **Why this type:** This question focuses on improving the user experience by showing the user the different places that have discounts on the day.

#### What are the top-rated restaurants near campus?

- **Importance for the App:** To satisfy this data-drive question, the app need to have a rating feature. 

- **Why this type:** For the user is important to know which are the better restaurants close to the university.

### Type 3

####  Which are the less frequently used restaurant filters such as price, type of food, location, and others?

- **Importance for the App:** Is essential because it informs the developer about the filters that users don't frequently use. Consequently, the developer can consider whether to retain or remove these less-utilized filtering functionalities. 

- **Why this type:** The developer has to evaluate which are the core features he needs to maintain, so he may consider remove functionalities related to filtering that are not used.


## **2. Analytics pipeline (AP).**

We opted for Firebase as the chosen platform to facilitate the utilization of these services, primarily based on the recommendations provided by our teaching assistants. Firebase offers a comprehensive suite of services that empower us to construct our Analytics pipeline seamlessly. In this particular sprint, we employed the following Firebase services: Storage, which we utilized to store image URLs; Firestore, serving as the backbone for our databases; Authentication, which ensures secure user access; and Crashlytics, employed to capture telemetry data. Leveraging these Firebase services, we are well-equipped to compute essential Key Performance Indicators (KPIs) and commence our journey toward continuous improvement. For a visual representation of our system, please refer to the accompanying diagram.

Official Documentation Reference: Firebase is a robust platform offering a wide range of services for mobile and web app development. You can explore the official Firebase documentation at [Firebase Documentation](https://firebase.google.com/docs) for detailed information on its services and capabilities.

![image](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60121052/5092cdd3-5140-4b16-99d1-91c39cbfc02b)

![image](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60121052/e0536bd2-36e5-478e-a2e9-c39b2593c72c)

Here some of our first insight based on connections to the DB:

![image](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60121052/75a111f0-2d53-466b-94a3-f7b1a5e94f9a)


## **3. Architectural design (AD).**

![image](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60121052/1f5bc6ba-6d05-4c19-b491-5a05c463271d)

https://drive.google.com/file/d/15y9UDnem-GCQlJhvIZ2wObWd-Eg8pBKi/view?usp=sharing

### Design patterns (AP).

1. App services: We adopted this design pattern as it enabled us to decouple the classes utilized by the services from the classes responsible for their implementation. This, in turn, enhances code reusability and reduces complexity in each class.

2. DAO: The reason for implementing DAO stems from our necessity to access various databases, each of which employs distinct formats for storing information. By employing DAO, we can seamlessly access this information without the need to constantly switch or adapt to different database formats.

3. Singleton: Created of DB access, main app, GPS. This ensure that a class has only one instance and provides a global point of access to that instance, which can be valuable for managing shared resources or enforcing a single point of control within an application. It helps prevent multiple instances from being created, thus saving memory and maintaining consistency in the application's state.

4. Factory: Use for the instance of restaurants and plates. Cause it abstracts the object creation process, it make it easier to adapt to changing requirements and promoting code reusability by centralizing the creation logic.

5. MVVM (MVC / MVC Web): 
* The Model represents the application's data and business logic. It is responsible for managing and manipulating the data, as well as enforcing the business rules of the application. For this case are the service with Firebase.
* The View is responsible for presenting the user interface to the user. Each of the views.
* The ViewModel acts as an intermediary between the Model and the View. We present it as a listener or controler in the sence that it exposes the data and commands that the View needs to display and interact with the data. 

## **4. List of implemented features (IF).**

1. Authentication: BD Connection.

2. Obtaining dishes and restaurants: BD Connection.

3. Display top-rated dishes on the home screen: They are sorted by the dish's rating (Smart Feature). [What are the top-rated restaurants near campus?](https://github.com/ISIS3510Team35/ISIS3510_202310)

4. Display dishes with offers: The dishes with a discount are shown. [What are the restaurants that offer promotions or discounts on the day?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final#what-are-the-restaurants-that-offer-promotions-or-discounts-on-the-day)

5. Use of filters in dish search: See which filters are used less frequently, as well as their performance. [Which are the less frequently used restaurant filters such as price, type of food, location, and others?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final#which-are-the-less-frequently-used-restaurant-filters-such-as-price-type-of-food-location-and-others)

6. Display restaurants organized by proximity to your current location: (Smart Feature)

7. When you enter the university's range, it indicates that you are within the valid range of the application. (CAF/SM)

8. Redirect to Google Maps when searching for a restaurant's location: (External Services)


## **5. Ethics Video.**
[Ethical Implications](https://youtu.be/ypl0_w8aXnc)


## Corrections:

### Sprint 1

#### Empathy Map
![EmpathyMap](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/78066378/da0f7b62-a9c8-485f-88c4-b0fdcbafdb89)


#### Business Questions

#### Among the most popular features available in the last version of the app, which one has the highest user engagement (measured by amount of time spent on the feature) and also does not crash frequently? (Type 5)

- **Importance for the App:** Understanding the relationship between user engagement and feature stability can guide us in making informed decisions about feature prioritization and optimization.

- **Why this type:** This question combines elements of type 2 (user engagement) and type 1 (app stability) inquiries. It helps us identify if the most popular features are also the most stable, allowing us to focus on enhancing both user experience and app performance.

#### Updated VD Map

![VD_MAP drawio (1)](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/145b714a-9ab3-4066-8a94-6493ed4634e3)


### MS7

1. *Value Proposition*: We YES include the answers to the following questions: How the smart features help me to generate value? How the CAS features help me to generate value?
	* https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/MS7#how-do-the-key-features-of-the-university-gastronomic-offer-mobile-application-contribute-to-its-value-proposition
	* https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/MS7#in-what-ways-do-the-university-gastronomic-offer-apps-features-help-students-make-informed-dining-choices-near-campus
	* https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/MS7#how-the-smart-features-help-me-to-generate-value
	* https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/MS7#how-the-cas-features-help-me-to-generate-value

2. *Palette*: We YES include the rationale. It reflect why you chose each of those colors for your palette, the effect/experience you want to transfer to your users.
	* https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/MS7#color-palette

3. *Prototype*: All six views implemented with video and code support.
	* https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/MS7#mockup
	* https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/MS7#flutter-prototype
	* https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/MS7#kotlin-prototype

4. *Navigational Patterns*: Organize  navigation and flow of the info in the app.
	* https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/MS7#navigation