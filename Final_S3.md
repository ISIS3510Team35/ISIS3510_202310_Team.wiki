# CODE:

* [Flutter](https://github.com/ISIS3510Team35/FlutterTeam)
* [Kotlin](https://github.com/ISIS3510Team35/KotlinTeam)


## 1. Eventual Connectivity Strategies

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

# 2. Implemented Features

### Old & New

1. Authentication: BD Connection.

2. Obtaining dishes and restaurants: BD Connection.

3. Display top-rated dishes on the home screen: They are sorted by the dish's rating (Smart Feature). [What are the top-rated restaurants near campus?](https://github.com/ISIS3510Team35/ISIS3510_202310)

4. Display dishes with offers: The dishes with a discount are shown. [What are the restaurants that offer promotions or discounts on the day?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final#what-are-the-restaurants-that-offer-promotions-or-discounts-on-the-day)

5. Use of filters in dish search: See which filters are used less frequently, as well as their performance. [Which are the less frequently used restaurant filters such as price, type of food, location, and others?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final#which-are-the-less-frequently-used-restaurant-filters-such-as-price-type-of-food-location-and-others)

6. Display restaurants organized by proximity to your current location: (Smart Feature)

7. When you enter the university's range, it indicates that you are within the valid range of the application. (CAF/SM)

8. Redirect to Google Maps when searching for a restaurant's location: (External Services)

9. Show the favorite plates of the user.

# 3. Business questions for the sprint:

### Type 1

#### How long did the app take (ms) in average to load ?

- **Importance for the App:** This question is important to us because it directly affects the customer experience and satisfaction. A lower load time represent a better user experience to the user, specially when it's short of time.

- **Why this type:** It's directly relate to type 1 due that has to do with the app's resources and performance.

#### How many app crashes were recorded over the past week?

- **Importance for the App:** This question is important to the team because knowing if the app is crashing frequently is essential for us to take action and fix it. It helps us ensure a smoother user experience and maintain the app's reliability.

- **Why this type:** It's type one because its response relates to the app's performance during user execution.

### Type 2

#### Which were the students' favorite ?

- **Importance for the App:** This information is important for the user, because they can save their favorite dishes so they can repeat them later, benefiting the experience on the app.

- **Why this type:** It is a type 2 question because the user is the consumer of the answer, so they can see what their favorite dishes are in the application, benefiting the user experience.

### Type 3

####  Which section is more frequently used by users, 'My Favorites' or 'Promotions'?

- **Importance for the App:** The developers need this information in order to adjust the view's structure, considering the most frequently used section.

- **Why this type:** Because the user experience is enhanced when developers redesign the view accordingly, but the data is not shown to the user.


# 4. Eventual connectivity strategies:

## Analysis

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

# 5. Local storage strategies:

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

# 6. Multi threading strategies

- Loading Images Asynchorinusly. In that case we use multiple threads.

- Accessing DB, we use courutines and isolates (for Kotlin and Flutter) to retrieve information without messing with the main thread

- Making requests to internet.

# 7. Caching strategies

Our implementation uses chache images in memory. The library used in images in both plattforms allows for set caching policies. In this case we set a percentage of the application available memory. Also we check the weak references option that allows to the Garbage Collector free space dinamically if the device runs out of memory.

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

# Ethics Video
[Ethics Video](https://youtu.be/GBqyNoCzweY)

# Individual Contributions

All members equally contributed to the Sprint 3 Deliverable.

**Daniel Andrés Bernal Cáceres**

* Redaction and improvement of Wiki Organization
* Implementation BQ Type 3. [Which section is more frequently used by users, 'My Favorites' or 'Promotions'?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final_S3#which-section-is-more-frequently-used-by-users-my-favorites-or-promotions)
* Participate in Local Storage and Caching Strategies
* Participate in the meetings discussing possible solutions.

**Juan Pablo Martinez Pineda**

* Redaction and improvement of Wiki Organization
* Implementation BQ Type 2. [Which were the students' favorite ?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final_S3#which-were-the-students-favorite-)
* Participate in Local Storage and Caching Strategies
* Participate in the meetings discussing possible solutions.

**Daniel Fernando Gómez Barrera**

* Redaction and improvement of Wiki Organization
* Implementation 2 BQ Type 1. [How long did the app take (ms) in average to load ?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final_S3#how-long-did-the-app-take-ms-in-average-to-load-) [How many app crashes were recorded over the past week?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final_S3#how-many-app-crashes-were-recorded-over-the-past-week)
* Participate in Local Storage and Caching Strategies
* Participate in the meetings discussing possible solutions.

**Melissa Lizeth Contreras Rojas**

* Redaction and improvement of Wiki Organization
* Implementation BQ Type 3. [Which section is more frequently used by users, 'My Favorites' or 'Promotions'?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final_S3#which-section-is-more-frequently-used-by-users-my-favorites-or-promotions)
* Participate in Local Storage and Caching Strategies
* Participate in the meetings discussing possible solutions.

**Santiago Bobadilla Suarez**

* Redaction and improvement of Wiki Organization
* Implementation 2 BQ Type 1. [How long did the app take (ms) in average to load ?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final_S3#how-long-did-the-app-take-ms-in-average-to-load-) [How many app crashes were recorded over the past week?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final_S3#how-many-app-crashes-were-recorded-over-the-past-week)
* Participate in Local Storage and Caching Strategies
* Participate in the meetings discussing possible solutions.

**Daniel Martínez Calle**

* Redaction and improvement of Wiki Organization
* Implementation BQ Type 3. [Which section is more frequently used by users, 'My Favorites' or 'Promotions'?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final_S3#which-section-is-more-frequently-used-by-users-my-favorites-or-promotions)
* Participate in Local Storage and Caching Strategies
* Participate in the meetings discussing possible solutions.