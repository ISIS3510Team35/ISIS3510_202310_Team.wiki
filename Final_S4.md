# Sprint 4 - Deliverable

## Links to Code

* [Flutter](https://github.com/ISIS3510Team35/FlutterTeam)
* [Kotlin](https://github.com/ISIS3510Team35/KotlinTeam)

## Propose and justify the value proposition of your app

### Problem

The University Gastronomic Offer problem revolves around the challenge of providing students with accessible and appealing lunch options near campus. Many students struggle with making a decision about where to have lunch, which might seem like a trivial matter but can have a significant impact on their daily routine and overall well-being. This issue is particularly pertinent in university settings where students often have limited time between classes and other commitments. The problem affects both newcomers who are unfamiliar with the available options and the routines of the campus, as well as experienced students who might be returning to studies after a hiatus or pursuing advanced degrees. Addressing this problem could not only enhance the dining experience for students but also contribute to a more efficient and productive academic environment by minimizing the time and energy spent on deciding where to eat, under complex restrictions of money, diets and group opinion.

### Solution

Our solution, the University Gastronomic Offer mobile application, addresses the common problem faced by university students in finding accessible and appealing lunch options near campus. We offer a comprehensive and user-friendly platform that revolutionizes the dining experience for students, enhancing their overall well-being and academic efficiency.

### Key Features:

* **Comprehensive Restaurant Listings:** Our app provides a complete list of restaurants near the university, including the most popular ones located a bit further away. Restaurants are sorted by proximity, making it easy for users to find nearby options.

* **Detailed Menus:** Each restaurant on our app features a detailed menu, organized into sections for easy navigation. Users can browse through the offerings, view prices, and plan their meals accordingly.

* **Customized Preferences:** We understand that students have diverse dietary preferences, financial constraints, and food limitations. Our app takes these factors into account, allowing users to filter and search for restaurants that align with their specific needs, whether it's budget-friendly options, dietary restrictions, or group preferences.

### Value Proposal

Our University Gastronomic Offer mobile application offers a one-stop solution to the persistent problem of finding suitable lunch options near campus. It empowers students to make informed choices, save time, and enjoy a more satisfying and diverse dining experience while contributing to a more efficient and productive academic life.

* **Time and Energy Savings:** By offering a convenient platform to explore dining options, our app minimizes the time and energy students spend on deciding where to eat, especially during tight schedules between classes and commitments.

* **Enhanced Well-being:** Making informed dining choices contributes to students' overall well-being by ensuring they have access to meals that align with their preferences and dietary requirements.

* **Boosted Academic Productivity:** Our solution simplifies the dining decision-making, letting students swiftly pick their meals. This means they can concentrate better on their studies and other tasks, making their academic life more productive.

* **Culinary Exploration:** Our app encourages culinary exploration by introducing students to a wide range of restaurants, including hidden gems that might be slightly farther from campus. This promotes a diverse dining experience.

# Kotlin Team
## Pre Profiling

### CPU Threads
![CPU_THREADS-BEFORE](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/78066378/555e4dd0-62e0-4b79-9bf7-06ceab9147ba)
For the FuD app the deployment of these threads is driven by the crucial task of retrieving data from diverse external sources, especially when it involves multiple stages like gathering information and filtering down to the selected dish or restaurant.

Within this multithreading architecture, threads collaborate to execute distinct tasks concurrently, including fetching and processing data, and updating the main thread or UI. The substantial thread count doesn't necessarily mean simultaneous execution; threads are instantiated, execute specific tasks, and then terminate upon completion. This dynamic thread management optimizes resource utilization and mitigates congestion.

The high number of threads, results from the demanding process of extracting data from external sources. This involves multiple steps, each potentially executed on a separate thread for operational efficiency, such as initiating data requests and handling responses.

![ENERGY-BEFORE](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/78066378/cd7bbfde-6d4b-49c6-ad7c-67ef90d54ec8)

### Energy Management
In an environment devoid of peaks, the energy consumption throughout the entire scenario remains consistently constant. This sustained stability reflects the dedication of maintaining a steady and low level of energy usage, contributing to an uninterrupted and energy-efficient gastronomic offer experience. The absence of notable fluctuations in energy consumption underlines the app's commitment to providing users with a seamlessly optimized performance across different scenarios.

![MEMORY-BEFORE](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/78066378/88fb375f-3aec-4743-a638-9ed7c2dac3d6)

### Memory Management
In the previous graph we could see the memory management of the Tachiyomi app when the user is navigating between screens. We see a rise in the memory allocated for the Native. The reason of this is because for some screens it is needed to process the data, storage files and access to external resources. Also, at the moment of refreshing the UI switching between screens and the increasing number of threads in another reason for this increase in the memory making it go from less than 200mb to more than 300mb in barely seconds.

The surge in native memory might trigger more frequent garbage collector (GC) calls to free up memory and reclaim unused resources. While GC is essential for memory management, frequent calls can introduce performance overhead, causing intermittent pauses in the application.
Users might notice occasional stuttering or hiccups in the application's responsiveness, especially during garbage collection events. This can detract from the seamless and smooth user experience that is desirable in any application.

The garbage collector is called 6 times along this process but curiously every time it’s called the memory storage increases never decreases. Meaning that the app every time is going to consume more memory calls the garbage collector.

![MEMORY_ALLOCATIONS2-BEFORE](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/78066378/560b104d-7209-4971-906e-7ec73fd6aac4)

### Memory Allocations
1. 500k allocations for Object[]:
* The high number of allocations for Object[] indicates that the application frequently creates arrays to hold references to objects of various classes. These arrays might be utilized for purposes such as collections or other data structures.

2. 41k allocations for int[]:
* The allocation count for int[] suggests that the application frequently uses arrays to store primitive integer values. This might be related to data structures, numerical computations, or other scenarios where arrays of integers are employed.

3. 13k allocations for byte[]:
* The allocation count for byte[] suggests that the application frequently works with arrays of bytes, often used to store binary data. This could be related to file I/O, network communication, or other scenarios involving the manipulation of raw binary data.

4. 15k allocations for String:
* The high allocation count for String indicates that the application creates a significant number of strings. This could be due to string manipulation, processing user input, or handling textual data.

5. 9k allocations for Class:
* The allocation count for Class suggests that the application is involved in reflective operations or dynamic class loading. This might be the result of using features like reflection or creating instances of classes dynamically.

These numbers provide insights into the memory usage patterns of the application. Large numbers of allocations may impact the performance and memory footprint of your app.

## Micro-Optimizations
1. Avoid creating unnecessary objects (e.g., objects inside a loop)
* This principle is generally followed in the code of FuD app. There are no obvious unnecessary object creations inside loops or elsewhere.
2. Avoid creating unnecessary objects inside the View.onDraw Method (Android)
3. Prefer primitive types over wrappers, i.e., int vs. Integer
* The FuD app code generally uses primitive types where appropriate. For example, the user ID is represented as Int instead of Integer.
4. Use indexed loops instead of iterator and for-each loops
5. Use memory friendly data structures (e.g., ArrayMap, SparseArray)
6. In Android, avoid using the findViewById frequently. Use binding
* The FuD app code doesn't use findViewById frequently
7. Use relative layouts or constraint layouts instead nested linear layouts
8. Use linters and code analyzers to detect micro-optimization opportunities (e.g., Lint for Android, and infer for iOS)
9. Use components with transparent backgrounds to avoid overdrawing. In Android you can use the Overdraw detector and Hierarchy Viewer tools to detect overdrawing
10. Reduce APK and bundle size
11. Remove unused resources (e.g., bitmaps, files, xmls, etc)
12. Use the lifecycle methods properly to avoid memory/energy leaks
13. If you are using inner classes, in Android the classes should be static to avoid leaks generated by strong implicit references
14. Use weak references to avoid memory leaks when doing multithreading

15. Separation of Concerns:
* The FuD app code is separated for the UI components into smaller functions, making the code more readable and maintainable.
16. Reusability:
* In the login screen there are created reusable components like HeaderImage, EmailField, PasswordField, etc., which is good for maintaining a consistent UI and reduces redundancy.
17. ViewModel Usage:
* The interaction with the ViewModel is appropriately handled, and state is observed using observeAsState.
18. Modifiers:
* We are making use of Modifier to apply styling and layout constraints. This is a key concept in Compose.
19. Explicit Resource Usage:
* We've used explicit resource IDs for images and drawables, making it easy to understand and manage resources.

## 4. Pos Profiling


# Flutter Team
## Pre Profiling
![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/144629da-cbe4-41e9-ab5b-002491c856ad)
Before implementing micro optimizations we can identify problems in terms of CPU usage and Memory leaks, memory allocation up to 500MB and jigzaw pattern can be identified.
  
![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/1989a30a-6f53-4174-bc5a-1a55d29f6ac3)
### CPU
By analysing CPU threads by themselves the threads that have the most usage are 1.raster and 1.ui, the first one is defined to build widgets and logic components, the second one is incharge to take instructions from UI and translates them to the graphics cards. This shows that UI can be inproved overrall.
  
![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/c1b7c089-e4ea-4630-bb3e-83e916fd1a33)
![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/5f018684-f85e-493a-b803-334f2a332382)
### MEMORY MANAGEMENT
Memory leaks are present in the app, it can be seen the jigzaw pattern, and recurrent garbage collector actions, those are indicators of poor memory management. The garbage collector actions are not visible in terms of effectiveness, indicating issues of memory allocations.
  
![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/bf9e78b2-8e53-4c66-8c2a-5da23f06370b)
### MEMORY ALLOCATIONS
As said in the last section, there are issues in terms of memory allocation, by profiling it can be identified that in a short timespan there was up to 280 K memory allocations and 93K deallocations, with up to 1.700.700 B in overrall shallow size of LinkedHashMap elements, this is somethig that needs to be improved to achive a better performance app.
  

![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/e991de83-9549-497e-b020-f56aa1274b09)
### ENERGY
Finally, in terms of energy comsumptions we found a consistence usage with a low impact, so it can be said that there aren't  energy leaks.

## Micro-Optimizations
1. Avoid creating unnecessary objects (e.g., objects inside a loop)
<img width="400" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/b38d35ed-8ca3-48f8-8ef0-2c6d33142263">
<img width="400" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/dfdbfcfe-8110-4a0b-87c0-b136dc90d6b1">
  
The BLoC element was created in the app router and passed to some of the views and created in others, however, it don't allow to correctly dispose the resources, generating memory leaks. 
By changing the instantiation, the BLoC element can be correctly dispose when the view is deleted, avoiding memory leaks.

2. Prefer primitive types over wrappers, i.e., int vs. Integer
lib/services/models/plate_model.dart
<img width="492" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/69613310/71e5b274-6ece-4ec7-8248-3793c7fdb33f">

The last are the examples of the primitive type we use in all the project.

3. Use indexed loops instead of iterator and for-each loops
lib/services/resources/firebase_logic.dart
<img width="896" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/69613310/676b93b4-6fde-4df7-aa37-d472d767aee4">

We only use indexed loops in all the code we build, like in the example above.

4. Use memory friendly data structures (e.g., ArrayMap, SparseArray)  
lib/services/resources/firebase_logic.dart
<img width="1024" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/69613310/f2609970-8bef-4817-b191-6e712b8264ee">
  
During the implementation of different views we have used structures like Map for implement some of the funcionalities in the app

5. Use components with transparent backgrounds to avoid overdrawing. In Android you can use the Overdraw detector and Hierarchy Viewer tools to detect overdrawing  

By using flutter we avoid overdrawing
  
6. Reduce APK and bundle size  
  
We removed dead code to reduce APK and bundle size.

7. Remove unused resources (e.g., bitmaps, files, xmls, etc)  
  
We remove images and files from asset folder that were unused

8. Explicit Resource Usage  
  
For avoiding using excessive memory for cache from firebase, we defined a maximum cache size, with that we defined an explicit memory usage for retrieving data

## Pos Profiling
The profiler after applying micro optimizations shown better performance in terms of memory and CPU.
The average memory consumption was 300MB, 50MB bellow the pre-optimization scenario, with peeks up to 350MB, in the last scenario the peek was above 500MB.  
In terms of CPU, the threads activity was better distribuited in comparisson to the last scenario. Energy consumption was constant bettween scenarios.  
![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/1d592da7-a030-408c-bcc6-2075e87ff2e0)
### CUP

![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/e4c51e1c-8214-4bfa-a434-1e059cec2af7)
### MEMORY MANAGEMENT

![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/1abe48ac-ced4-4769-b62a-13dc4fc1ee54)
### ENERGY MANAGEMENT
## New Views
* Register View - Melissa Contreras - Daniel Bernal
<img width="200" alt="image" src="https://github.com/ISIS3510Team35/FlutterTeam/assets/69613310/db954976-6be5-4b79-9d41-dd0e66156b5d">
<img width="200" alt="image" src="https://github.com/ISIS3510Team35/FlutterTeam/assets/69613310/62669a11-5b59-44eb-ab48-aba4ce3fac29">
<img width="200" alt="image" src="https://github.com/ISIS3510Team35/FlutterTeam/assets/69613310/d214a90e-50aa-44a3-8b75-77a6dc0efc24">
<img width="200" alt="image" src="https://github.com/ISIS3510Team35/FlutterTeam/assets/69613310/1711f8c2-09cd-4534-8cf2-0754edf49329">

* Forget Password View - Melissa Contreras - Daniel Bernal
<img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/69613310/50efc4fc-c772-4bc4-86da-719f5de53953">
<img width="190" alt="image" src="https://github.com/ISIS3510Team35/FlutterTeam/assets/69613310/31abf9de-3473-4024-b10f-b357d17c0ab2">
<img width="220" alt="image" src="https://github.com/ISIS3510Team35/FlutterTeam/assets/69613310/5fd93210-4af2-4473-8008-23ef9768ffe0">
<img width="220" alt="image" src="https://github.com/ISIS3510Team35/FlutterTeam/assets/69613310/33889d68-1b2d-468f-91d1-dc66cb62aac0">
<img width="190" alt="image" src="https://github.com/ISIS3510Team35/FlutterTeam/assets/69613310/e31a5663-fd02-4b5f-b4c8-24ee257aea4c">

* Account View - Daniel Martínez - Juan Pablo Martinez
<img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/24eb41cf-1654-46cf-bff0-df2401e71147">
<img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/2c8e95fb-7cfc-4019-83b3-9fd01a053fd7">
<img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/1dbc94ec-9b32-4286-8882-3aa709bba906">
<img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/fbfeb666-4925-4d6f-9156-09b5df3383a1">

* Home View - Santiago Bobadilla - Melissa Contreras - Daniel Martinez (Top 3, Favoritos, Ofertas, Recomendaciones)

<img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60121052/089d1d87-db05-421d-83b3-5cc4b1babee5">
<img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60121052/bfd13c62-aca3-4bcc-8b1e-6b0357356ed0">
<img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60121052/3bdcdd5f-e13e-4f83-9b5f-7e44a586013d">
<img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60121052/884caa03-5326-4911-8dae-b60ce2454e63">

* Detail Plato - Santiago Bobadilla
<img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60121052/4e7fad96-a398-40cb-83f6-4c40e79e2aa8">

* Detail Restaurante - Santiago Bobadilla
<img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60121052/8a31e5a3-697e-497b-bc49-50832ffcba3d">

* All Platos - Santiago Bobadilla
<img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60121052/c265ca37-3c77-47a4-9113-6c2b3aff886a">

* Results Filtro - Santiago Bobadilla - Daniel Martinez
<img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60121052/646376d2-9382-4bbe-8cd0-0e9474f773f7">

  

## Functionalities and Design Details
### Features Sprint 2

1. Authentication: BD Connection.

2. Obtaining dishes and restaurants: BD Connection.

3. Display top-rated dishes on the home screen: They are sorted by the dish's rating (Smart Feature). [What are the top-rated restaurants near campus?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final_S4#what-are-the-top-rated-restaurants-near-campus)

4. Display dishes with offers: The dishes with a discount are shown. [What are the restaurants that offer promotions or discounts on the day?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final_S4#what-are-the-restaurants-that-offer-promotions-or-discounts-on-the-day)

5. Use of filters in dish search: See which filters are used less frequently, as well as their performance. [Which are the less frequently used restaurant filters such as price, type of food, location, and others?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final_S4#which-are-the-less-frequently-used-restaurant-filters-such-as-price-type-of-food-location-and-others)

6. Display restaurants organized by proximity to your current location: (Smart Feature)

7. When you enter the university's range, it indicates that you are within the valid range of the application. (CAF/SM)

8. Redirect to Google Maps when searching for a restaurant's location: (External Services)

### Features Sprint 3

9. Show the favorite plates of the user. [Which were the students' favorite?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final_S4#which-were-the-students-favorite-)

### Features Sprint 4

10. Display the most consulted restaurants by the user. [Which are the most frequently consulted restaurants of the user?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final_S4#which-are-the-most-frequently-consulted-restaurants-of-the-user)

11. Display recommended dishes to the users based in the most used filters ('vegetarian' or 'vegan'): (Smart Feature)

### Bussiness Questions Sprint 2

#### Type 2

##### What are the restaurants that offer promotions or discounts on the day?

- **Importance for the App:** When the user is searching for new dining places on a tight budget, having access to various discounts and daily deals is beneficial for their knowledge.

- **Why this type:** This question focuses on improving the user experience by showing the user the different places that have discounts on the day.

##### What are the top-rated restaurants near campus?

- **Importance for the App:** To satisfy this data-drive question, the app need to have a rating feature. 

- **Why this type:** For the user is important to know which are the better restaurants close to the university.

#### Type 3

#####  Which are the less frequently used restaurant filters such as price, type of food, location, and others?

- **Importance for the App:** Is essential because it informs the developer about the filters that users don't frequently use. Consequently, the developer can consider whether to retain or remove these less-utilized filtering functionalities. 

- **Why this type:** The developer has to evaluate which are the core features he needs to maintain, so he may consider remove functionalities related to filtering that are not used.

### Bussiness Questions Sprint 3

#### Type 1

##### How long did the app take (ms) in average to load ?

- **Importance for the App:** This question is important to us because it directly affects the customer experience and satisfaction. A lower load time represent a better user experience to the user, specially when it's short of time.

- **Why this type:** It's directly relate to type 1 due that has to do with the app's resources and performance.

##### How many app crashes were recorded over the past week?

- **Importance for the App:** This question is important to the team because knowing if the app is crashing frequently is essential for us to take action and fix it. It helps us ensure a smoother user experience and maintain the app's reliability.

- **Why this type:** It's type one because its response relates to the app's performance during user execution.

#### Type 2

##### Which were the students' favorite ?

- **Importance for the App:** This information is important for the user, because they can save their favorite dishes so they can repeat them later, benefiting the experience on the app.

- **Why this type:** It is a type 2 question because the user is the consumer of the answer, so they can see what their favorite dishes are in the application, benefiting the user experience.

#### Type 3

#####  Which section is more frequently used by users, 'My Favorites' or 'Promotions'?

- **Importance for the App:** The developers need this information in order to adjust the view's structure, considering the most frequently used section.

- **Why this type:** Because the user experience is enhanced when developers redesign the view accordingly, but the data is not shown to the user.


### Bussiness Questions Sprint 4


#### Type 2

##### Which are the most frequently consulted restaurants of the user?

- **Importance for the App:** This question is important to us cause it's on line with the main purpose of the app: the user can find gastronomic offer that fits it's desires. 

- **Why this type:** The user may want to recap what he usually get's for lunch and the price he end paying for it to decide at the moment what to do (User experience interaction).

#### Type 3

#####  Which view of the application is the one in which the user spends the least time?

- **Importance for the App:** Let developers know what application view is not being used consistently by the end user, so they can be removed or redesigned to increase usability.

- **Why this type:** The developer has to evaluate which are the views he needs to maintain, so he may consider removing or redesigning those views that users see the least amount of time.

#### Type 4

##### What are the peak dining hours and preferred cuisine choices of university students in our app during the last semester?

- **Importance for the App:** This data is valuable for third-party companies, such as restaurants and food delivery services, as it allows them to optimize their staffing and menu offerings to cater to the preferences and busy hours of university students.

- **Why this type:** Our business can monetize this data by offering insights and trends to local restaurants, helping them make informed decisions on operating hours and menu diversity to attract and serve more students effectively.

### Eventual connectivity strategies
In order to define a complete schema for handling the eventual connectivity scenarios, we are dividing them into the different views.

### Login View

* **Event Description:** The login view is responsible for capturing user login credentials and initiating the login process. For this view or team designed the classic two fields for an user to authenticate; the username or email and the corresponding password to those.

* **System Response:** After the user provides the login credentials, the system attempts to authenticate the user. It then responds with an error message if the login fails. In case the login succeeds the user is redirected to the home view.

* **Possible Antipatterns:** Some possible antipatterns could be the unsecured storage of login information and the inefficient login processes that could lead to delays or errors in authentication.

* **Caching + Retrieving Strategy:** The system needs caching and retrieving strategies at the moment of the authentication process of the login. We make a petition to the firebase database in the cloud and retrieve the users collection, which has all the registered users at the moment.

* **Storage Type:** Use secure local storage for caching login credentials. This data is store in data structures that ensures fast access to them and data protection regulations.

* **Storage Data Type:** We store the login credentials needed for the authentication process, in our case the user and the password. The data types of the login credentials are both strings. This is because the user or email could make use of all the characters in the alphabet, any number and special characters in the ASCII table. For the password, if us, the developers limited the use of any of these 3 types mentioned previously then the password is going to be less secure and more easy to decipher.

### Home View

* **Event Description:** The Home View is responsible for displaying the top-rated plates, those currently on offer, and the user's favorites. It is designed to ensure that users can access this information even when an internet connection is unavailable.

* **System Response:** In response to this event, the system checks the local storage on the user's phone to retrieve the required information. It then presents the available data to the user based on this response.

* **Possible Antipatterns:** One common approach to address this situation is to employ caching and local storage. However, if the amount of information is substantial, it's advisable to inform the user with a message indicating the unavailability of certain data.

* **Caching + Retrieving Strategy:** The device employs a caching and retrieving strategy where it stores only essential files for each card.

* **Storage Type:** SQL Table is used for storing the data.

* **Storage Data Type:** The data is organized within a single table, following the schema of a relational database, with relationships established as necessary. This enables efficient management and retrieval of related information.

### Plate & Restaurants View 

* **Event Description:** While navigating through the app, users anticipate accessing detailed information about plates and restaurants. In the event of a lost connection, the system endeavors to preserve critical information or notifies the user accordingly.

* **System Response:** In such scenarios, the system notifies the user that the displayed information is from the last saved version, if it was saved previously. It displays pertinent details, even if partially available. However, if complete local storage of all information is not feasible, the app notifies the user accordingly.

* **Possible Antipatterns:** The app might display a message to inform the user about the situation, along with providing partial information about certain details.

* **Caching + Retrieving Strategy:** The application stores essential details of each object to enable swift retrieval when needed.

* **Storage Type:** The stored data is retrieved from the same table used for storing the top-rated items and offers, thus utilizing a table-based storage system.

* **Storage Data Type:** The information is organized in an SQL Table, leveraging the benefits of a relational database, ensuring efficient data management and retrieval.

### Filters View

* **Event Description:** The Filters View becomes active once the user initiates a search based on specific criteria and proximity to their current location. In the absence of an internet connection, the retrieval and sorting of this filtered and detailed information become more challenging.

* **System Response:** Considering the extensive data that needs to be preserved, an effective approach would be to disable the feature temporarily and notify the user about the connectivity issue.

* **Possible Antipatterns:** An alert message would be necessary to communicate the connectivity problem to the user. Meanwhile, intelligent preservation of certain elements is recommended.

* **Caching + Retrieving Strategy:** The current caching and retrieval strategy might not be the most optimal solution for this particular scenario.

* **Storage Type:** Similarly, the data for this feature will be stored in a SQL table, just as it is for other views in the application.

* **Storage Data Type:** The information saved in the table will expand as more files are added, with additional relationships established depending on the specific requirements, ensuring a comprehensive and organized data storage solution.

To establish the best strategies, we address several key aspects:

- **Single Points of Failure:**
  - In the login process, users may be unable to enter if they lack connectivity, leading to the app not loading.
  - The HomeView should ideally display products and restaurants; without connectivity, users may encounter empty screens and potentially encounter IndexOutOfBounds errors.
  - In the search view, a lack of connectivity can result in users expecting search results that won't be available.
  - When the app loads basic information in cache but lacks detailed data, users might enter a detailed view and find no content.
  - On the user's first app launch, it is expected that they log in, and the app loads seamlessly. Without logging in, access to the app should be restricted.

- **Features Requiring an Offline Experience:**
  - Searching for elements stored in cache.
  - Accessing favorite products.
  - Displaying products (images and data) on the HomeView.

- **Storage Limitations in Devices:**
  - Local storage is only utilized if the user's device has sufficient space available.

## Strategies
- Use local storage and cache to retrieve data and send it to the database later.
- Messages informing when the connection is lost.
- Block the requests until the connection is available.
- Implement specific policies for disk and memory usage

### Local storage strategies
## Caching Images in Disk (Cache falling back to network)

In our app, we employ local storage to cache images efficiently. The Coil library automates this process, but for optimizing storage usage, we manually configure certain parameters. Our objective is to ensure that we don't excessively consume device storage, so we've established a policy where a maximum of 3% of the available storage space is allocated for caching images locally. To maintain traceability we also set the cache directory (cacheDir) as the location for storing these images. This setting is not the default, but it helps the device identify which information can be deleted in case the disk runs out of space.

```kotlin
ImageLoader(this).newBuilder()
            .diskCachePolicy(CachePolicy.ENABLED)
            .diskCache {
                DiskCache.Builder()
                    .maxSizePercent(0.03)
                    .directory(cacheDir)
                    .build()
            }
```

When caching images on local disk we use the strategy falling back to network, . As a result we do not perform network checks to determine if we already have the image stored locally, if we store a image in local disk the likelyhood that the image change is very low and also is also not sensible data that will cause problems if it is not updated. This strategy optimizes performance and minimizes unnecessary network requests.

## Database (Cache then network)

We use a database to store information related to dishes, restaurants, and user data. To enhance data retrieval speed and manage offline resources efficiently, we have implemented the Repository pattern. Our primary approach for handling eventual connectivity issues is "Cache then Network." In order to decrease loading times, we first fetch cached data. After that, the repository invokes a singleton network object within a coroutine, which consults the data collection stored in Firebase and updates information as required.

It is very important to update data because some of them are for example prices and the user will falsely believe, to thats why we implement here Cache then Network and not Cache Falling Back to Network, we show what we have in cache but we checked if the data is updated. 

In the next image it can be seen how we handled the information. All these layers are clearly delimited in our code.
![image](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/c432e3ed-164f-4a5b-9ab6-cef3cb609465)
Source: https://marcoatschaefer.medium.com/onion-architecture-explained-building-maintainable-software-54996ff8e464

### Multi-threading strategies

- Loading Images Asynchorinusly. In that case we use multiple threads.

- Accessing DB, we use courutines and isolates (for Kotlin and Flutter) to retrieve information without messing with the main thread

- Making requests to internet.

### Caching strategies
ur implementation uses chache images in memory. The library used in images in both plattforms allows for set caching policies. In this case we set a percentage of the application available memory. Also we check the weak references option that allows to the Garbage Collector free space dinamically if the device runs out of memory.

```kotlin
ImageLoader(this).newBuilder()
            .memoryCachePolicy(CachePolicy.ENABLED)
            .memoryCache {
                MemoryCache.Builder(this)
                    .maxSizePercent(0.1)
                    .weakReferencesEnabled(true)
                    .build()
            }
```

## Ethics Video
[Ethics Video SPRINT 4](https://youtu.be/RPHo7pv6U28)