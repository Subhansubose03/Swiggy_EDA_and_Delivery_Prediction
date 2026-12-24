# Swiggy EDA — What to Say for Each Chart

**Q1. Restaurants by city.** "Kolkata has the most restaurants (1,346, about 15%), followed by Mumbai and Chennai. Surat has the fewest at 512."

**Q2. Delivery time by city.** "Kolkata is clearly the slowest, averaging about 68 minutes, while Ahmedabad is fastest at about 45. The differences between cities are statistically significant."

**Q3. Price by city.** "Mumbai and Bangalore are the most expensive, averaging around 390 and 380. Surat and Hyderabad are the cheapest. The typical (median) price is 300 in most cities, so the gap comes from a few expensive restaurants."

**Q4. Ratings.** "37.7% of listings carry a rating of exactly 2.9 with only '80 ratings', which looks like a default placeholder, so I excluded them. Among the genuinely rated restaurants the average is 4.11 and about 74% are rated 4.0 or higher."

**Q5. Price vs rating.** "Most restaurants are mid-priced, between 151 and 300. Premium restaurants (500+) have the highest average rating at 4.23, but the link between price and rating is weak."

**Q6. Delivery time vs rating.** "Ratings stay around 4.1 whether delivery takes 40 or 60 minutes. Only the slowest group (over 70 minutes) dips slightly, so speed alone doesn't explain ratings."

**Q7. Top cuisines.** "Chinese is the most common cuisine (2,588 restaurants), then North Indian, Indian, Fast Food and Beverages. There are 600 distinct cuisines in total."

**Q8. Cuisine comparison.** "Among the top 12 cuisines, Desserts and Continental have the highest ratings (about 4.18 and 4.17), and Biryani the lowest (4.00). Continental is also the most expensive at about 539."

**Q9. Popularity vs rating.** "Restaurants with more ratings tend to be rated a little higher, but the effect is small. Restaurants in the '80 ratings' group are left out because their rating isn't real."

**Q10. Areas.** "Rohini, Chembur and Kothrud have the most restaurants. Among areas with 30+ restaurants, Ellisbridge and Himayatnagar are fastest (about 33 to 34 minutes), and Jadavpur and Dumdum in Kolkata are slowest (80 to 85 minutes)."

**Q11. Chain vs independent.** "Chain restaurants deliver faster (47 vs 55 minutes) and are rated slightly higher (4.19 vs 4.10). Also, only 16% of chain listings lack a genuine rating compared with 40% of independents."

**Q12. Delivery time distribution.** "The average delivery takes 54 minutes and about 31% of deliveries take more than 60 minutes. That share is 70% in Kolkata but only 5% in Mumbai."

**Q13. Price segment vs delivery.** "Premium restaurants are slightly slower (56 minutes) than budget ones (52 minutes). The difference is statistically significant but small."

**Q14. Number of cuisines vs rating.** "Offering more cuisines doesn't improve ratings; the average stays near 4.1 for every group. Once the placeholder values are removed there is no real pattern."

**Q15. Correlation heatmap.** "All relationships are weak. Chain status has the strongest link to delivery time (negative, meaning chains are faster). No single numeric variable strongly explains rating or delivery time."

**Prediction.** "I predicted delivery time with three models. Gradient Boosting was best, with an average error of about 9.7 minutes against 11.8 for a simple average. City, especially Kolkata, was the strongest predictor. Because distance and traffic aren't in the data, it explains only about a third of the variation."

**30-second summary:** "Delivery speed depends mostly on the city: Kolkata is slow and Mumbai and Ahmedabad are fast. Ratings are generally high among genuinely rated restaurants and aren't strongly linked to price, speed or cuisine variety. Chains perform a bit better than independents. A good data-quality catch was that over a third of ratings were a fake default of 2.9."
