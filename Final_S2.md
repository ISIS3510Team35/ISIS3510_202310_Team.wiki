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

#### Context Canvas
![Context Canvas](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/78066378/e11fbc0b-0431-4f6b-910d-86495211f902)


#### Empathy Map
![EmpathyMap](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/78066378/da0f7b62-a9c8-485f-88c4-b0fdcbafdb89)


#### Business Questions

#### Among the most popular features available in the last version of the app, which one has the highest user engagement (measured by amount of time spent on the feature) and also does not crash frequently? (Type 5)

- **Importance for the App:** Understanding the relationship between user engagement and feature stability can guide us in making informed decisions about feature prioritization and optimization.

- **Why this type:** This question combines elements of type 2 (user engagement) and type 1 (app stability) inquiries. It helps us identify if the most popular features are also the most stable, allowing us to focus on enhancing both user experience and app performance.

#### Updated VD Map

![VD_MAP drawio (1)](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/145b714a-9ab3-4066-8a94-6493ed4634e3)

#### Functional Scenarios

#### 1

**Context:** I just finished university after a long day of classes and just realized that I missed lunch due to all the work I had to do. I don't have much time to buy food, and I can't eat meat because I'm a vegetarian. I also have a work meeting as an assistant teacher. That's why I opened this new app and searched for vegetarian restaurants in the area. The app showed me the available options, their prices, and how far they were from my location. I'm thrilled that I can now purchase the lunch I need, which is of good quality and conveniently close to me.

**User Action:** Since I couldn't lunch earlier and I need to look for food in a limited amount of time, I go into the app and search for vegetarian restaurants near my location.

**System Response**: The app shows me the restaurants that are near my location. Each restaurant includes the offer, prices, and location. Filter by type of offer.

**Execution Context:** The user is sending requests to search for specific type of restaurants in the app. 

#### 9

**Context:** It's a sunny day, and I've decided to have a picnic with friends at a park near my university campus. We're looking forward to a fun day outdoors and want to order some food for our picnic.

**User Action:** Due to the proximity to the university campus, I decide to use the app and search for restaurants that offer picnic-friendly menu options. I'm specifically interested in restaurants that provide takeaway or delivery services to the park.

**System Response:** The app presents me with a list of nearby restaurants known for their picnic-friendly menu choices. I can see details about each restaurant, such as the types of food they offer, prices, and whether they provide takeaway or delivery options. This makes it easy for me to select the perfect food options for our picnic, ensuring a delightful outdoor dining experience with my friends.

**Execution Context:** The user is sending requests to search for specific restaurants that cater to a picnic outing with friends near the university campus.

#### 10

**Context:** I'm a newcomer at the university and I have made some friends during the first semesters of my undergraduate program. I have asked for some food recommendations near campus so I can eat healthier and continue with a balanced diet on my daily basis asa student, however, my friends do not know many restaurants in the area so they cannot give me a recommendation or a small review for a place that matches my needs. 

**User Action:** I hear about a new app that shows the gastronomic offer near campus and I want to give it a try, so I install it in my phone. I open it and I want to look up for vegan options that are close to my current location, so I decide to use the filters available in the app to match my needs.

**System Response:** The app lists many nearby food places that match the criteria that I specified. I can see the whole information of each one of the restaurants, mainly the menu and the prices of each dish.

**Execution Context:** The user sends a series of requests to search for specific vegan and health restaurants near the university.


#### Quality Scenarios

#### 3

**Scenario Name:** Connectivity issues while searching

**Quality Attributes:** Eventual connectivity

**App Status and Context:** The user walks the campus while looking for a place to eat in the app. The app displays the restaurants near the user's location.

**Changes in the Context:** The user enter in a zone with low connectivity

**System Reaction:** Notify the user of connectivity issues and save the actual state to the local cache so the user can access the information offline.

#### 7

**Scenario Name:** Low Luminosity Environment

**Quality Attributes:** Usability

**App Status and Context:** The user is using the app to search for a restaurant during the evening in an area with minimal street lighting, resulting in low luminosity. The app is showing its views with a high level of brightness. 

**Changes in the Context:** The user's phone screen is set to automatic brightness adjustment, reducing screen brightness due to the low ambient light.

**System Reaction:** The app detects the low luminosity environment and automatically adjusts its user interface to provide enhanced visibility in low-light conditions. This includes increasing text size, enhancing contrast, and enabling a dark mode option if available, ensuring that users can comfortably navigate the app and read restaurant information even in challenging lighting conditions.

#### 8

**Scenario Name:** Voice Assistance for Blind Users

**Quality Attributes:** Accessibility

**App Status and Context:** The user is visually impaired and relies on a screen reader or voice assistant software to interact with their smartphone. The app provides the information using Text-to-Speech.

**Changes in the Context:** The user launches the restaurant-finding app to search for nearby dining options using voice commands.

**System Reaction:** The app provides auditory feedback and responds to voice commands, allowing visually impaired users to effortlessly search for restaurants, access menus, read reviews, and place orders using natural language. The user receives clear and detailed vocal descriptions of restaurant options, ensuring an inclusive and user-friendly experience for all.

#### 9

**Scenario Name:** Maintenance of the app

**Quality Attributes:** Availability

**App Status and Context:** The user just went out of class and wants to look up for food near the university since it's time for his lunch break. The app is displaying the login view.

**Changes in the Context:** The user is trying to log in the app to look up for a food place to go and check all of the important information that he wants to know, however, the app is in maintenance at that moment

**System Reaction:** The app displays a message to notify the user that the app is unavailable at that moment due to occasional maintenance

#### 10

**Scenario Name:** Users log in for an special offer

**Quality Attributes:** Availability, Scalability

**App Status and Context:** It's lunch time and a lot of students have heard about a food special offer near campus that has just been released. The app shows them the new offer in the restaurants view.

**Changes in the Context:** They all log in the app to check if the special offer it's still available in the well-known restaurant that advertised it

**System Reaction:** There's a significant growth in the amount of the requests per second that the app and the back have to process. As the system experiences a gradual increase in load, it scales resources such as CPU, memory, or network bandwidth to handle the additional demand. Response times may start to degrade slightly.

#### 11

**Scenario Name:** User Profile Deletion

**Quality Attributes:** Data Privacy, Usability

**App Status and Context:** The user has decided to delete their account and all associated data from the restaurant-finding app. The app is currently displaying the home view.

**Changes in the Context:** The user initiates the account deletion process within the app settings.

**System Reaction:** Upon receiving the account deletion request, the app verifies the user's identity through authentication to ensure data privacy and security. Once confirmed, the system permanently deletes all user data, including personal information, search history, and preferences. A confirmation message is displayed to the user, and they are logged out of the app.

#### 12

**Scenario Name:** Multilingual Support

**Quality Attributes:** Internationalization, User Experience

**App Status and Context:** The user is an international student who prefers using the app in their native language, which is not the default language of the app.

**Changes in the Context:** The user accesses the app settings and selects their preferred language from a list of available languages. The app is currently displaying the home view.

**System Reaction:** The app seamlessly switches its interface and content to the user's selected language, providing a localized experience. All menus, restaurant names, food descriptions, and user-generated content are displayed in the chosen language.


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