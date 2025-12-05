Project Title
Weather Impact Analysis on Online Food Delivery Sales in Chennai

Project Overview
This project analyzes how weather conditions (Rainy, Hot, Cloudy, Winter)
influence online food delivery trends in Chennai. It combines 15,000+ food
order records with 2 years of hourly weather data, performs feature
engineering to classify daily weather, and creates insights on sales,
top cuisines, top restaurants, and customer behavior.

Dataset Description
• chennai_zomato_orders_15000.xlsx → Contains order-level details  
• chennai_hourly_weather_2023_2024.xlsx → Contains hourly weather data  
• merged_orders_weather_daily.csv → Final processed dataset  

Weather Classification Rules
• Rainy → rain_mm > 0 OR weather text includes "rain/storm/shower"
• Hot → temperature >= 28°C
• Winter → temperature <= 22°C OR months Dec–Feb
• Cloudy → All remaining cases

Key Insights
• Cloudy days saw the highest number of orders.
• Winter evenings had the highest average order value.
• Biryani and Pizza remained top-performing items across all weather.
• BBQ and Chinese spiked during rainy days.
• Some restaurants had heavy weather dependence, while others were stable.

Visualizations
![Sales by Weather](visuals/total_sales_by_weather.png)
![Orders by Weather](visuals/order_count_by_weather.png)
![AOV by Weather](visuals/avg_order_value_by_weather.png)

