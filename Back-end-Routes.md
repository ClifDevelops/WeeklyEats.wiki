>## Back-end Routes
>>### GET /Meals
>>>* Get/display the meals associated with the current user.
>>### POST /Meals
>>>* Create a new meal on the database from a user-input form. If an ingredient does not exist on the ingredient table, add it.
>>### GET /Meals:id
>>>* Display the specific meal, associated ingredients, and instructions.
>>### POST /Meals:id
>>>* Edit the recipe/ingredients.
>>### DELETE /Meals:id
>>>* Delete a meal off the database.
>>### GET /Staples
>>>* Display the staples associated with current user.
>>### POST /Staples
>>>* Edit the staples associated with current user.
>>### GET /GroceryLists
>>>* This will retrieve the last grocery list on the table for the associated user
>>### POST /GroceryLists
>>>* This will post the user compiled grocery list to the database.