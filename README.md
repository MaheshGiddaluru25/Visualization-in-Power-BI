# Visualization-in-Power-BI
#Overview: - 
we are an analyst for a chain of restaurants. The company has collected data on customer reviews and ratings from various branches worldwide. Our task is to clean and transform the dataset to uncover insights efficiently that can help improve customer satisfaction, menu preferences and overall service quality.

#Dataset: - 
•	Restaurant ID: - Unique Identifier
•	Restaurant Name: - Name of the Restaurant
•	Country code: - Country in which restaurant is located
•	City: - Name of the city
•	Cuisines: - Name of the cuisines available in the restaurant
•	Average Cost for two: - Cost for two people in different currencies
•	Currency: - Currency of the country
•	Price Range: - Range of price of food
•	Aggregate Rating: - Average Rating out of 5
•	Rating color:- depending upon the average rating color
•	Votes: - Number of ratings casted by people


#Tasks to Perform

1.	Merge the two tables using power Query or DAX

2.	To understand which city is most expensive for food, plot a column chart which shows the average cost for two for each city


3.	In the dataset, we need to see which city contributes to what % of the total number of restaurants. Plot a chart for the same. Which city has the greatest number of restaurants in this dataset

4.	For each Cuisine (Cuisine combination), plot the total number of votes. Cluster the bar/column chart by the Rating color. This means that in each cluster of cuisine, there will be multiple bars/columns- one for each  rating colour.

5.	Create a slicer for the country name and a slicer for city

6.	On a map, plot the number of restaurants in each country. A country with more restaurants should have a larger bubble size. Each bubble should show the split of rating colour

7.	Create a matrix for average cost for two for each cuisine. Each currency should have a separate column in the matrix.

8.	We want to see an average which country has highest average aggregate rating along with the number of restaurants in each country. create a combination chart for the same. The column legend should be currency

9.	Create cards for total votes, number of restaurants, number of cities and average aggregate rating
