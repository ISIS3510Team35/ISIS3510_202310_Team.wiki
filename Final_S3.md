## 1. Eventual Connectivity Strategies

In order to define a complete schema for handling the eventual connectivity scenarios, we are dividing them into the different views.

### Login View

* **Event Description:**

* **System Response:**

* **Possible Antipatterns:**

* **Caching + Retrieving Strategy:**

* **Storage Type:**

* **Storage Data Type:**

### Home View

* **Event Description:**

* **System Response:**

* **Possible Antipatterns:**

* **Caching + Retrieving Strategy:**

* **Storage Type:**

* **Storage Data Type:**

### Plate

* **Event Description:**

* **System Response:**

* **Possible Antipatterns:**

* **Caching + Retrieving Strategy:**

* **Storage Type:**

* **Storage Data Type:**

### Restaurantes

* **Event Description:**

* **System Response:**

* **Possible Antipatterns:**

* **Caching + Retrieving Strategy:**

* **Storage Type:**

* **Storage Data Type:**

### Filtros

* **Event Description:**

* **System Response:**

* **Possible Antipatterns:**

* **Caching + Retrieving Strategy:**

* **Storage Type:**

* **Storage Data Type:**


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

### Type 3

####  Which section is more frequently used by users, 'My Favorites' or 'Promotions'?

- **Importance for the App:** The developers need this information in order to adjust the view's structure, considering the most frequently used section.

- **Why this type:** Because the user experience is enhanced when developers redesign the view accordingly, but the data is not shown to the user.

### Type 4

#### Which were the students' favorite ?

- **Importance for the App:** This information is important for third-party companies, such as restaurants or bars, because they can see the special plates students feel the most interested in. 

- **Why this type:** We, as a business, can make profit from selling this data to restaurant managers so that they can make decisions about what special offers to sell. Also it benefit the user experience.

# 4. Eventual connectivity strategies:

- Use local storage and cache to retrieve data and send it to the database later.
- Messages informing when the connection is lost.
- Block the requests until the connection is available.

# 5. Local storage strategies:

- Caching
- Database

# 6. Multi threading strategies

- Flutter isolates
- Coroutines

# 7. Caching strategies

- Network only
- Cache only
- Caching falling back to network

# Ethic Video