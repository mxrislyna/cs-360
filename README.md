# Alyana Weight Tracking App – CS 360 Portfolio Artifact

## Project Overview & User Needs

This app enables users to enter their weight (along with defining a target weight) in order to monitor whether they are losing or gaining weight. Users require an easy-to-use app to manage their weight data without extra functions being provided. Functionality needed for this app includes setting up and logging into an account; maintaining a SQLite database containing details relating to users, their weights, and their target weights; and being able to add, modify, and remove weight data. Users can also elect to receive text messages to advise them when they meet their target weight.

## User-Centered UI & Key Features

As mentioned above, the app provides users with functionality to both set up and log into their accounts, including prompts for entering usernames and passwords. Users can then view their current and target weights together with past weights. They can add, modify, and remove weight data and also change their target weight. Users can also control whether they wish to receive text messages via another screen. Throughout the app, colors, well-labeled buttons, and easy-to-use controls were employed to assist users in effectively using the app and prevent users from becoming overwhelmed by the range of functions provided.

## Coding Approach & Reusable Strategies

Throughout development, I divided up tasks to manage (for example, designing the app screens, managing the SQLite database, and checking user inputs). Components were then linked together and tested as I did so. Separately managing the database functions from those used to control the app also assisted me in identifying and resolving issues. Going forward, I will continue to use this method of developing and testing apps. Furthermore, I will maintain good practice by ensuring my code remains well structured.

## Testing & What It Revealed

I used the Android Studio emulator to test my app. Specifically, I tested functions relating to setting up and logging into an account, adding, modifying, and removing weight data, and changing a user’s target weight. I also tested the SMS functionality and checked whether the app responded appropriately when users reached their target weight. However, I still need to verify that actual text messages can be sent using a physical Android phone with an active cellular connection. Testing is important to identify and address issues—for instance, where users leave fields blank, enter invalid details when logging in, or decline to allow the app to send texts. Testing showed me that even when users declined to allow text messages to be sent (using the `SEND_SMS` permission), key functions relating to managing weights were still accessible. Overall, testing highlighted the value of testing apps in various ways to ensure they function as intended.

## Innovation & Overcoming Challenges

While developing my app, I faced issues relating to both Android Studio and Gradle. Additionally, I had to think about scenarios where users may refuse to allow the app to send text messages. To overcome these challenges, I resolved the Android Studio and Gradle configuration issues and separated functions relating to checking permissions (such as sending texts) from core app functions. Further, I provided users with clear status feedback regarding their permission settings. Through doing so, I recognized the value of handling edge cases so that users are not prevented from accessing key aspects of an app due to one optional function being unavailable.

## Standout Component

I was especially successful at designing and linking together functions to enable users to add, edit, and remove weight data and alter their target weight. Linking these functions to the app allowed me to demonstrate a strong understanding of how app logic, database operations, and user interface design can be combined to produce a working mobile app.
