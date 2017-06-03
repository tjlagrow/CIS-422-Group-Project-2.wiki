The developers' guide to using "name of App". This document includes the design decisions, modular features, and architecture layout.

## Concept

### Front-End

(//TODO Dan and Je)

### Back-End

#### Clarifai
(//TODO Randy)

#### Spoonacular

After going through several recipe API, we came across the Spoonacular API.  WOW! Is this comprehensive! The API lets us do 50 API calls a day (we have been careful and diligent as we test, creating many stubs and sample inputs and outputs).  The API has beautiful documentation for a gaggle of different calls you can make.  The calls we make is a Search Recipe By Ingredients, Recipe Search, and Ingredients in String search.

We call 10 recipes by the ingredients passes, and check to see the if the recipe has instructions.  We only add the recipe if it comes with instruction on how to make the meal.