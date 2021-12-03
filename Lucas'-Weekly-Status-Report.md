## 09.10.2021

* This week was mostly environment setup and reading through documentation.
* Android Studio was having some issues connecting with the Dart/Flutter SDKs and that took some time to figure out.


## 09.17.2021

* Created wireframe for application
* Initial app tested/committed on emulator and phone
* Research into effective ways to filter ingredients and recipes
* Compared similar apps for finding a niche/selling point
* Read through documentation to learn the Flutter framework and Dart
* Created Firebase database (considering starting with only a JSON file so I don't need to worry about accessing database or APIs)
* No issues/roadblocks this week


## 09.24.2021

* Created the initial user interface for the application
* More documentation/api research
* Created firebase database and connected to app
* Attempted to grab data from api and upload to database (decided against it due to weird formatting of ingredients)
* Next Sprint will focus on the creation, uploading, and displaying of custom recipes on the app

## 10.01.2021

* Added Prefab button for creating new recipes
* Created a form page (though still working out how to connect it to the prefab through the navigation)
* Form page contains key information to fill out, such as recipe name, ingredients, etc
* Current challenges are figuring out how to get that information to be stored on firebase, how to allow the user to upload images, proper way to structure the ingredients form so that there won't be duplicates of the same ingredient, and that the amount can be consistent
* Will probably start with using metric system for measurements and add a conversion later on

## 10.08.2021

* Pretty unproductive week due to midterms and project deadline at internship
* Filling out the form now creates a new text block on the home screen with all the key information
* Trying to figure out how to allow the user to click to edit existing recipes

## 10.22.2021

* Swapped from local storage using Shared Preferences to Firebase, and started implementing SQLite
* Added functionality and form to edit recipe data
* Streamlined the process for adding ingredients
* Current challenges mainly with async await not uploading the data to Firebase.

## 10.29.2021

* Submitting recipe now properly uploads to Firebase
* Homepage properly renders existing recipes
* Challenges on how to structure data such that recipes can be filtered

## 11.05.2021

* Off-week, focused on some interviews/other class/work projects
* Cleaned up code structure
* Explored how other applications filtered data

## 11.12.2021

* Refactored code, remade the UI/screens
* Able to edit/delete recipes
* Pictures added to the recipes
* Required to enter information on the recipes
* Started inventory screen and search/filtering functions (not working atm)

## 11.19.2021

* Having issues getting the inventory and search/filter functions to work
* Browsed forums/wikis to find solution
* Hopefully something works by next week

## 11.26.2021

* Probably some dependency problems with firebase and material UI, as adding the filtering functions prevents the code from running properly
* Mainly focused on cleaning up existing code and fixing some minor bugs
* Backend functions to keep database content consistent with each other

## 12.03.2021

* Added cross platform functionality for web app and iOS
* Attempted to fix the filtering functions
* Added tags in the backend to be used for future development (sweet and savory dishes, etc)