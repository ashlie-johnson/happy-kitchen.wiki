Action | Query Type | Information | Frequency

The action that a user takes to trigger the query. | The type of query (read or write). | The document fields that are either written or returned by the query. | How frequently your application runs the query.Queries that are run frequently benefit from indexes and should be optimized to avoid lookup operations.

Create new recipe--------------------write---tags, picture, URL, cook time, serving size, ingredients, instructions, recipe ID?---moderate

Change recipe tags-------------------write---tags---------------------------------------------------------------------------------rare

Change recipe picture----------------write---picture------------------------------------------------------------------------------rare

Change recipe URL--------------------write---URL----------------------------------------------------------------------------------rare

Change cook time---------------------write---cook time----------------------------------------------------------------------------rare

Change serving size------------------write---serving size-------------------------------------------------------------------------rare

Change ingredients-------------------write---ingredients--------------------------------------------------------------------------rare

Change instructions------------------write---instructions-------------------------------------------------------------------------rare

See all recipes----------------------read----recipe IDs?, tags, pictures, cook times, serving sizes-------------------------------very often

See 1 recipe-------------------------read----recipe ID?, tags, picture, URL, cook time, serving size, ingredients, instructions---very often

Filter/search recipes by name, tag---read----same as see all recipes--------------------------------------------------------------very often

Delete recipe------------------------write---recipe IDs?--------------------------------------------------------------------------rare