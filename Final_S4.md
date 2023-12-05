# CODE:

* [Flutter](https://github.com/ISIS3510Team35/FlutterTeam)
* [Kotlin](https://github.com/ISIS3510Team35/KotlinTeam)

## 1. Propose and justify the value proposition of your app basing on your implemented features, implemented business questions, proposed revenue model, and collected data.







## 2. Pre Profiling

### CPU_THREADS
![CPU_THREADS-BEFORE](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/78066378/555e4dd0-62e0-4b79-9bf7-06ceab9147ba)
For the FuD app the deployment of these threads is driven by the crucial task of retrieving data from diverse external sources, especially when it involves multiple stages like gathering information and filtering down to the selected dish or restaurant.

Within this multithreading architecture, threads collaborate to execute distinct tasks concurrently, including fetching and processing data, and updating the main thread or UI. The substantial thread count doesn't necessarily mean simultaneous execution; threads are instantiated, execute specific tasks, and then terminate upon completion. This dynamic thread management optimizes resource utilization and mitigates congestion.

The high number of threads, results from the demanding process of extracting data from external sources. This involves multiple steps, each potentially executed on a separate thread for operational efficiency, such as initiating data requests and handling responses.

![ENERGY-BEFORE](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/78066378/cd7bbfde-6d4b-49c6-ad7c-67ef90d54ec8)

### ENERGY MANAGEMENT
In an environment devoid of peaks, the energy consumption throughout the entire scenario remains consistently constant. This sustained stability reflects the dedication of maintaining a steady and low level of energy usage, contributing to an uninterrupted and energy-efficient gastronomic offer experience. The absence of notable fluctuations in energy consumption underlines the app's commitment to providing users with a seamlessly optimized performance across different scenarios.

![MEMORY-BEFORE](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/78066378/88fb375f-3aec-4743-a638-9ed7c2dac3d6)

### MEMORY MANAGEMENT
In the previous graph we could see the memory management of the Tachiyomi app when the user is navigating between screens. We see a rise in the memory allocated for the Native. The reason of this is because for some screens it is needed to process the data, storage files and access to external resources. Also, at the moment of refreshing the UI switching between screens and the increasing number of threads in another reason for this increase in the memory making it go from less than 200mb to more than 300mb in barely seconds.

The surge in native memory might trigger more frequent garbage collector (GC) calls to free up memory and reclaim unused resources. While GC is essential for memory management, frequent calls can introduce performance overhead, causing intermittent pauses in the application.
Users might notice occasional stuttering or hiccups in the application's responsiveness, especially during garbage collection events. This can detract from the seamless and smooth user experience that is desirable in any application.

The garbage collector is called 6 times along this process but curiously every time it’s called the memory storage increases never decreases. Meaning that the app every time is going to consume more memory calls the garbage collector.

![MEMORY_ALLOCATIONS2-BEFORE](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/78066378/560b104d-7209-4971-906e-7ec73fd6aac4)

### MEMORY ALLOCATIONS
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

## 3. Micro-Optimizations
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
## 2. Pre Profiling
![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/144629da-cbe4-41e9-ab5b-002491c856ad)

![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/1989a30a-6f53-4174-bc5a-1a55d29f6ac3)
### CPU

![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/c1b7c089-e4ea-4630-bb3e-83e916fd1a33)
![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/5f018684-f85e-493a-b803-334f2a332382)
### MEMORY MANAGEMENT

![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/bf9e78b2-8e53-4c66-8c2a-5da23f06370b)
### MEMORY ALLOCATIONS

![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/e991de83-9549-497e-b020-f56aa1274b09)
### ENERGY
## 3. Micro-Optimizations

## 4. Pos Profiling

![imagen](https://github.com/ISIS3510Team35/ISIS3510_202310_Team/assets/60227192/52d6e9a8-5e1e-44b0-9a98-51562c499c0f)

### MEMORY MANAGEMENT