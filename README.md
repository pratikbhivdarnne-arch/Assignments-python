# Assignments-python

import pandas as pd

# Load dataset
df = pd.read_csv("cars.csv")   # <- replace with your file name after downloading

# 1. Average price of all cars
avg_price = df['Price'].mean()
print("1. Average price of all cars: $", avg_price)

# 2. Car brand with highest average price
highest_avg_brand = df.groupby('Brand')['Price'].mean().idxmax()
print("2. Brand with highest average price:", highest_avg_brand)

# 3. Most common fuel type
common_fuel = df['FuelType'].mode()[0]
print("3. Most common fuel type:", common_fuel)

# 4. Cars with mileage > 200,000
high_mileage_count = (df['Mileage'] > 200000).sum()
print("4. Cars with mileage > 200,000:", high_mileage_count)

# 5. Distribution of cars by transmission
transmission_dist = df['Transmission'].value_counts()
print("5. Distribution by transmission:\n", transmission_dist)

# 6. Car model with highest price
highest_price_model = df.loc[df['Price'].idxmax(), 'Model']
print("6. Car model with highest price:", highest_price_model)

# 7. Average price by fuel type
avg_price_fuel = df.groupby('FuelType')['Price'].mean()
print("7. Average price by fuel type:\n", avg_price_fuel)

# 8. Cars from 2020 or later
cars_2020_or_later = (df['Year'] >= 2020).sum()
print("8. Cars from 2020 or later:", cars_2020_or_later)

# 9. Average engine size for each brand
avg_engine_brand = df.groupby('Brand')['EngineSize'].mean()
print("9. Average engine size by brand:\n", avg_engine_brand)

# 10. Car with lowest mileage
lowest_mileage_car = df.loc[df['Mileage'].idxmin(), ['Brand', 'Model', 'Mileage']]
print("10. Car with lowest mileage:\n", lowest_mileage_car)

# 11. Correlation between mileage and price
correlation = df['Mileage'].corr(df['Price'])
print("11. Correlation between mileage and price:", correlation)

# 12. Cars with more than 2 owners
owners_gt_2 = (df['Owners'] > 2).sum()
print("12. Cars with more than 2 owners:", owners_gt_2)

# 13. Average price of cars by year
avg_price_year = df.groupby('Year')['Price'].mean()
print("13. Average price by year:\n", avg_price_year)

# 14. Car with highest number of doors
highest_doors_car = df.loc[df['Doors'].idxmax(), ['Brand', 'Model', 'Doors']]
print("14. Car with highest number of doors:\n", highest_doors_car)

# 15. Average mileage for each fuel type
avg_mileage_fuel = df.groupby('FuelType')['Mileage'].mean()
print("15. Average mileage by fuel type:\n", avg_mileage_fuel)

# 16. Cars from Toyota
toyota_count = (df['Brand'] == 'Toyota').sum()
print("16. Number of Toyota cars:", toyota_count)

# 17. Average price of cars with automatic transmission
avg_auto_price = df.loc[df['Transmission'] == 'Automatic', 'Price'].mean()
print("17. Average price (Automatic cars):", avg_auto_price)

# 18. Car with highest owner count
highest_owner_car = df.loc[df['Owners'].idxmax(), ['Brand', 'Model', 'Owners']]
print("18. Car with highest owner count:\n", highest_owner_car)

# 19. Average engine size for diesel cars
avg_engine_diesel = df.loc[df['FuelType'] == 'Diesel', 'EngineSize'].mean()
print("19. Average engine size (Diesel cars):", avg_engine_diesel)

# 20. Cars with price > $10,000
price_gt_10000 = (df['Price'] > 10000).sum()
print("20. Cars with price > $10,000:", price_gt_10000)
