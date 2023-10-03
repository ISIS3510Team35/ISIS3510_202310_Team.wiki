## **1. Business questions (BQs).**

### Type 1

#### How many app crashes were recorded over the past week?

- **Importance for the App:** This question is important to the team because knowing if the app is crashing frequently is essential for us to take action and fix it. It helps us ensure a smoother user experience and maintain the app's reliability.

- **Why this type:** It's type one because its response relates to the app's performance during user execution.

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

![image](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60121052/e0536bd2-36e5-478e-a2e9-c39b2593c72c)

![image](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60121052/5092cdd3-5140-4b16-99d1-91c39cbfc02b)


## **3. Architectural design (AD).**



### Design patterns (AP).


## **4. List of implemented features (IF).**

1. Authentication: BD Connection.

2. Obtaining dishes and restaurants: BD Connection.

3. Display top-rated dishes on the home screen: They are sorted by the dish's rating (Smart Feature). [What are the top-rated restaurants near campus?](https://github.com/ISIS3510Team35/ISIS3510_202310)

4. Display dishes with offers: The dishes with a discount are shown. [What are the restaurants that offer promotions or discounts on the day?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final#what-are-the-restaurants-that-offer-promotions-or-discounts-on-the-day)

5. Use of filters in dish search: See which filters are used less frequently, as well as their performance. [Which are the less frequently used restaurant filters such as price, type of food, location, and others?](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/wiki/Final#which-are-the-less-frequently-used-restaurant-filters-such-as-price-type-of-food-location-and-others)

6. Display restaurants organized by proximity to your current location: (Smart Feature)

7. When you enter the university's range, it indicates that you are within the valid range of the application. (CAF/SM)

8 .Redirect to Google Maps when searching for a restaurant's location: (External Services)


## **5. Ethics Video.**

