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

![image](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/ddbcdd8b-5a59-4a35-9656-6d46f064fa82)


The deployment of threads in the FuD app is primarily centered around retrieving data from various external sources. This process is crucial, especially when it involves multiple stages such as gathering information and filtering it down to the selected dish or restaurant.

In this multithreading architecture, threads collaborate to perform different tasks simultaneously. These tasks include fetching and processing data, as well as updating the main thread or UI. Despite a high thread count, it doesn't necessarily mean all threads execute simultaneously. Threads are created, execute specific tasks, and terminate upon completion. This dynamic management optimizes resource usage and reduces congestion.

When the HomeActivity is initiated, the CPU usage reaches its maximum. This occurs because several asynchronous tasks begin to update information if there's a difference in the online version. Additionally, HomeActivity is resource-intensive due to its inclusion of numerous distinct images. While some are stored on disk and others in memory, the policies used for coil (presumably an image loading library) restrict their usage, leading the CPU to exert extra effort.

### Energy Management

![ENERGY-BEFORE](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/78066378/cd7bbfde-6d4b-49c6-ad7c-67ef90d54ec8)

In an environment devoid of peaks, the energy consumption throughout the entire scenario remains consistently constant. This sustained stability reflects the dedication of maintaining a steady and low level of energy usage, contributing to an uninterrupted and energy-efficient gastronomic offer experience. The absence of notable fluctuations in energy consumption underlines the app's commitment to providing users with a seamlessly optimized performance across different scenarios.

### Memory Management

![MEMORY-BEFORE](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/78066378/88fb375f-3aec-4743-a638-9ed7c2dac3d6)

In the chart before, we saw how the FuD app manages memory when users switch between screens. The memory used by the main system went up because some screens need to handle data, files, and outside stuff. Also, when the app updates the display between screens and uses more processes, it needs more memory. It went from using less than 200mb to over 300mb in just a few seconds.

This increase in memory might make the garbage collector clean up more often to free up space. But when it cleans up, it doesn't actually decrease the memory used. So, every time the garbage collector works, the app ends up using even more memory.

When the app opens screens with lots of pictures, that's when it uses the most memory, as shown in the CPU analysis.

### Memory Allocations

![MEMORY_ALLOCATIONS2-BEFORE](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/78066378/560b104d-7209-4971-906e-7ec73fd6aac4)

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
- Avoid creating unnecessary objects (e.g., objects inside a loop)

    This principle is generally followed in the FuD app's code. There are no apparent unnecessary object creations inside loops or elsewhere. That's mainly why we use an MVVM architecture in Kotlin, and we also have a repository pattern, so all the objects that are created are necessary to mantain granularity. In the ViewModels (where aggregation operations are performed before passing information to others), native Kotlin methods like 'sort' are used for organization without creating more objects.


- Avoid creating unnecessary objects inside the View.onDraw Method (Android)

  We don't create any object in the onDraw method, so it can't be micro-optimized in this way

- Prefer primitive types over wrappers, i.e., int vs. Integer
  
  The FuD app's code uses primitive types where appropriate. For instance, the user ID is represented as Int instead of Integer. The only cases where primitive variable wrappers aren't used are in LiveData to implement an observer pattern in the ViewModel and the view. This ensures that when there's a change in information, it gets updated. For instance, in the case of the three most recommended products on the home view, if the values change with ``_top3Products.value = top3Products``, it triggers a notification to the view about the change.

  ```kotlin
  private val _top3Products = MutableLiveData<List<ProductRestaurant>>()
  val top3Products: LiveData<List<ProductRestaurant>> = _top3Products
  ```

- In Android, avoid using the findViewById frequently

  The FuD app code doesn't use findViewById frequently because we use Kotlin Composer, a declarative way to recreate the UI.

- Use relative layouts or constraint layouts instead nested linear layouts
  
  We do not use relative layouts nor constraints layouts. That is beacause in the applicattion we use a declarative style, Kotlin Composer.

- Use linters and code analyzers to detect micro-optimization opportunities

  A Lint execution for Android was performed, which found various issues in the code. Only those impacting performance were modified

  ![image](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/6fd35a9e-6909-467a-a38e-0d2615018e26)

  - Unused Imported Directives: Libraries that are loaded but not used
    
    We removed those unused imported directives to optimize performance when interpreted or compiled.

    <img width="400" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/6481628a-a36a-413b-8887-1efedc4beca3">
    
    <img width="400" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/0e2cbb64-6bb4-4457-8673-4242d9630cf8">



  - Unused Symbols: Variables or values created but never used
    
    We removed also all variables created but never used. Like the unused imported directives, if the code is interpreted the app will load this information in memory.
   
    <img width="400" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/d43a30d5-6fe3-4dc7-8d37-5b0e7fd34577">

    ```kotlin
    private val newWordActivityRequestCode = 1
    ```

    ```kotlin
    val dbRepository = repository
    ```

    ```kotlin
    fun getInfo(infoKey: String) : String {
         return if (userInfo[infoKey] != null) userInfo[infoKey]!! else ""
    }
    ```

  - Control flow with empty body
   
    In order to optimize the code we delete al the if and else clauses that were empty.

    ```kotlin
    override fun onRequestPermissionsResult(
        requestCode: Int,
        permissions: Array<out String>,
        grantResults: IntArray
    ) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults)
        if(requestCode == 777){
            if(grantResults.isNotEmpty() && grantResults[0] == PackageManager.PERMISSION_GRANTED){
                loginViewModel.onLoginSelected()
            }
            else {
            
            }
        }
    }
    ```
  - Static Field Leaks

    There are some memory leaks, we send the context in each view model. We improved this, by calling the Application companion (static) object, and stopping sending the context in each view model.
    
    ![image](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/52c4e0bb-d186-453b-9208-fa3a5f1c04fc)
    
    For doing that we made some changes:

    The original code was:

    ```kotlin
    class HomeViewModel(private val context: Context, repository: DBRepository) : ViewModel() {
    ```
    ```kotlin 
    class HomeViewModelFactory(private val context: Context, private val repository: DBRepository) :
      ViewModelProvider.Factory {
      @RequiresApi(api = Build.VERSION_CODES.O)
      override fun <T : ViewModel> create(modelClass: Class<T>): T {
          if (modelClass.isAssignableFrom(HomeViewModel::class.java)) {
              @Suppress("UNCHECKED_CAST")
              return HomeViewModel(context, repository) as T
          }
          throw IllegalArgumentException("Unknown ViewModel class")
        }
      }
    ```
    ```kotlin
    class FuDApplication : Application(), ImageLoaderFactory {
        ...
        companion object {
           ...
        }
        ...
    }
    ```

    ```kotlin
    class HomeActivity : ComponentActivity() {
       private val homeViewModel: HomeViewModel by viewModels {
           HomeViewModelFactory( this, (application as FuDApplication).repository)
       }
       ...
    }
    ```
    The modified code was:
    
     ```kotlin
    class HomeViewModel(repository: DBRepository) : ViewModel() {
       val context = FuDApplication.getContext()
    }
    ```

    ```kotlin 
    class HomeViewModelFactory(private val repository: DBRepository) :
      ViewModelProvider.Factory {
      @RequiresApi(api = Build.VERSION_CODES.O)
      override fun <T : ViewModel> create(modelClass: Class<T>): T {
          if (modelClass.isAssignableFrom(HomeViewModel::class.java)) {
              @Suppress("UNCHECKED_CAST")
              return HomeViewModel(repository) as T
          }
          throw IllegalArgumentException("Unknown ViewModel class")
        }
      }
    ```
    ```kotlin
    class FuDApplication : Application(), ImageLoaderFactory {
        ...
        companion object {
           ...
           fun getContext(): Context {
             return this.getContext()
           }
        }
        ...
    }
    ```

    ```kotlin
    class HomeActivity : ComponentActivity() {
       private val homeViewModel: HomeViewModel by viewModels {
           HomeViewModelFactory( (application as FuDApplication).repository)
       }
       ...
    }
    ```
   

- Use components with transparent backgrounds to avoid overdrawing. In Android you can use the Overdraw detector and Hierarchy Viewer tools to detect overdrawing
  
  We changed all the scaffolds in Kotlin compose that had white background to transparent.

  <img width="778" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/d89fe026-c84a-496c-b5c8-5481a218487b">

- Reduce APK and bundle size

  Removing unused libraries we effectively reduced APK and bundle size.

- Separation of Concerns:

  The FuD app code is separated for the UI components into smaller functions, making the code more readable and maintainable.

- Reusability

  In the login screen there are created reusable components like HeaderImage, EmailField, PasswordField, etc., which is good for maintaining a consistent UI and reduces redundancy.

- ViewModel Usage

  The interaction with the ViewModel is appropriately handled, and state is observed using observeAsState.

- Modifiers

  We are making use of Modifier to apply styling and layout constraints. This is a key concept in Compose.

- Explicit Resource Usage:

  We've used explicit resource IDs for images and drawables, making it easy to understand and manage resources.

## Pos Profiling

### CPU Threads

![WhatsApp Image 2023-12-04 at 21 04 47_f52d4a29](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/47a44b77-6fb5-4ded-bc5d-aad39a4087ca)

As we can see the micro-optimization had effect on the CPU, in the previous running the CPU was close to 100% in the most demanding tasks (pulling data). Here, although still some optmization improvements remaining, it is clear there was a reduction of the processing effort (is now in 80-90%).

### Energy Management

![image](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/0b2ea81f-4894-4f4e-82b1-30ab304ac27f)

The energy management has a very similar behavior with respect to the previous running. We did not expect improvements in this aspect because just in very hard processing conditions the energy changes but as expected it

### Memory Management

![image](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/b89f6033-31aa-405a-bfae-b6911bb6f025)

This management was heavily impacted by the microptimizations. Probably, the elimination of the memory leaks (send application context in each view model) was the most important microptimization that cause this memory reductions.

## Views

- LoginView (Daniel Bernal)
  
  <img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/a5873172-e523-4340-9f13-28c78c9569ba">

- ForgotPasswordView (Daniel Bernal) **NEW VIEW SPRINT 4**

  <img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/7c8ca218-04eb-4ff7-a5e0-15b5e84cb7ee">

- RegisterView (Daniel Bernal) **NEW VIEW SPRINT 4**

  <img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/bd8510bc-eb30-4323-b5bb-b5e9b8023da7">

- HomeView
  - Original: Daniel F. Gómez B.
  - Latest Update (BQs and Features): Daniel F. Gómez B., Juan Pablo Martinez, Daniel Bernal
   
   <img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/f31f986d-9a81-4e3f-92fe-6b1da859b61d">
   <img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/6fc3a207-8022-4d20-b78f-41b2ec231078">

- ListView (Daniel F. Gómez B.) **NEW VIEW SPRINT 4**
  
  <img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/66528e6b-55eb-4fcd-ba45-bc52df8ac5eb">

- RestaurantView and ProductView (Juan Pablo Martinez)
  
  <img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/c7cbb953-4676-4423-9359-b88c86aea7f4">

- SearchView (Daniel F. Gómez B.)
  
  <img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/e36e28a2-ab9e-4a33-a515-6d49522fad57">
  <img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/bbff3678-2e5a-4941-b796-ca312bb60617">

- AccountView (Juan Pablo Martinez) **NEW VIEW SPRINT 4**
  
  <img width="180" alt="image" src="https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/29b114f5-6c17-4e87-a0c5-e3c91a49aeb2">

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

10. List of Dishes by Hour in Day (Breakfast, Lunch and Dinner)

11. Display recommended dishes to the users based in the most used filters ('vegetarian' or 'vegan'): (Smart Feature)

## Bussiness Questions Sprint 2

### Type 2

#### What are the restaurants that offer promotions or discounts on the day?

- **Importance for the App:** When the user is searching for new dining places on a tight budget, having access to various discounts and daily deals is beneficial for their knowledge.

- **Why this type:** This question focuses on improving the user experience by showing the user the different places that have discounts on the day.

### What are the top-rated restaurants near campus?

- **Importance for the App:** To satisfy this data-drive question, the app need to have a rating feature. 

- **Why this type:** For the user is important to know which are the better restaurants close to the university.

### Type 3

####  Which are the less frequently used restaurant filters such as price, type of food, location, and others?

- **Importance for the App:** Is essential because it informs the developer about the filters that users don't frequently use. Consequently, the developer can consider whether to retain or remove these less-utilized filtering functionalities. 

- **Why this type:** The developer has to evaluate which are the core features he needs to maintain, so he may consider remove functionalities related to filtering that are not used.

## Bussiness Questions Sprint 3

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


## Bussiness Questions Sprint 4


### Type 2

#### Which are the most frequently consulted restaurants of the user?

- **Importance for the App:** This question is important to us cause it's on line with the main purpose of the app: the user can find gastronomic offer that fits it's desires. 

- **Why this type:** The user may want to recap what he usually get's for lunch and the price he end paying for it to decide at the moment what to do (User experience interaction).

### Type 3

####  Which view of the application is the one in which the user spends the least time?

- **Importance for the App:** Let developers know what application view is not being used consistently by the end user, so they can be removed or redesigned to increase usability.

- **Why this type:** The developer has to evaluate which are the views he needs to maintain, so he may consider removing or redesigning those views that users see the least amount of time.

### Type 4

#### What are the peak dining hours and preferred cuisine choices of university students in our app during the last semester?

- **Importance for the App:** This data is valuable for third-party companies, such as restaurants and food delivery services, as it allows them to optimize their staffing and menu offerings to cater to the preferences and busy hours of university students.

- **Why this type:** Our business can monetize this data by offering insights and trends to local restaurants, helping them make informed decisions on operating hours and menu diversity to attract and serve more students effectively.

## Eventual connectivity strategies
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

## Local storage strategies
### Caching Images in Disk (Cache falling back to network)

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

### Database (Cache then network)

We use a database to store information related to dishes, restaurants, and user data. To enhance data retrieval speed and manage offline resources efficiently, we have implemented the Repository pattern. Our primary approach for handling eventual connectivity issues is "Cache then Network." In order to decrease loading times, we first fetch cached data. After that, the repository invokes a singleton network object within a coroutine, which consults the data collection stored in Firebase and updates information as required.

It is very important to update data because some of them are for example prices and the user will falsely believe, to thats why we implement here Cache then Network and not Cache Falling Back to Network, we show what we have in cache but we checked if the data is updated. 

In the next image it can be seen how we handled the information. All these layers are clearly delimited in our code.
![image](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/49533662/c432e3ed-164f-4a5b-9ab6-cef3cb609465)
Source: https://marcoatschaefer.medium.com/onion-architecture-explained-building-maintainable-software-54996ff8e464

## Multi-threading strategies

- Loading Images Asynchorinusly. In that case we use multiple threads.

- Accessing DB, we use courutines and isolates (for Kotlin and Flutter) to retrieve information without messing with the main thread

- Making requests to internet.

## Caching strategies
This implementation uses chache images in memory. The library used in images in both plattforms allows for set caching policies. In this case we set a percentage of the application available memory. Also we check the weak references option that allows to the Garbage Collector free space dinamically if the device runs out of memory.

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