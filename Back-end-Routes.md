>## Back-end Routes
>>### GET /Meals
>>>* Get/display the meals associated with the current user.
>>### POST /Meals
>>>* Create a new meal on the database from a user-input form.
>>### POST /Meals/edit
>>>* Edit the recipe/ingredients, take the mealId off the request body and query the database for the meal. 

>>### GET /ingredients
>>>* Get/display the ingredients from the database.
>>### POST /ingredients
>>>* Create a new ingredient on the database from a user-input form.
>>### Delete /ingredients
>>>* Delete an ingredient, take the ingredientId off the request body and query the database for the ingredient.