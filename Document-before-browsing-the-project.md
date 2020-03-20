#### Everything is built from scratch.
List of features and assumptions made during the project.
* used useReducer to maintain complex state logic. For a simple state used useState hook.
* As a search input to search the city you are based out of. Instead, you can allow location settings and the browser will set the location based on it. Clear out input won't remove the selected city. You can only change the city instead of de-selecting it.
* Maintaining single search input that changes its functionality based out of a switch.
  1) To search for restaurants based out of a city.
  2) Search for locality based on user input. And contains cuisines, categories in the dropdown. You can only see the locality inside the search and you will find the cuisines and categories selected under the search input.
* You can sort restaurants based on rating and price.
* You can filter based on user rating. (**As no filter is present through API. filtering is done on our end. And doesn't handle cases, your restaurants search doesn't have rating that user wanted to filter on it's first paginated API.**)
* No filter is applied on restaurant search when you find results on the dropdown. on select open modal with restaurant details.
