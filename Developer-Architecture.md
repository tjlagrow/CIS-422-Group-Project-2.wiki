The developers' guide to using "name of App". This document includes the design decisions, modular features, and architecture layout.

## Concept

### Front-End
Upon creating the front-end, we want to ensure there was friendly, easy to use and light-weight application skin. We use Bootstrap due to the large variety of classes, style, and icon we can utilized in creating a dynamic application. Along with Bootstrap, we used CSS for styling, and JS JQuery for slight more heavy function calls. 

As for the demo, we decided to take advantage of free flask hosting on pythonanywhere. Pythonanywhere will host our flask web-application. Within this hosted system, there are a lot of included modules and we are also have the ability to install additional ones. By having an open hosted web-app, we can allow users to test the app in real-time.
Although, there are limitation with pythonanywhere such as no being about to run pyaudio, which affects us demoing an audio supported MVP. 
### Back-End

#### Clarifai
(//TODO Randy)

#### Spoonacular

After going through several recipe API, we came across the Spoonacular API.  WOW! Is this comprehensive! The API lets us do 50 API calls a day (we have been careful and diligent as we test, creating many stubs and sample inputs and outputs).  The API has beautiful documentation for a gaggle of different calls you can make.  The calls we make is a Search Recipe By Ingredients, Recipe Search, and Ingredients in String search.

We call 10 recipes by the ingredients passes, and check to see the if the recipe has instructions.  We only add the recipe if it comes with instruction on how to make the meal.