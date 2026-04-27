Optimising NYC Taxi Operations using EDA
 Project Overview

This project focuses on analyzing New York City taxi trip data to uncover patterns in ride demand, trip duration, and operational efficiency. The goal is to generate actionable insights that can help improve taxi allocation, reduce idle time, and enhance overall service efficiency.

Problem Statement

The goal is to analyse patterns in the data that can inform strategic decisions to improve service efficiency, maximise revenue, and enhance passenger experience.Taxi services in NYC generate large volumes of trip data daily. However, without proper analysis, it is difficult to:

Identify peak demand periods
Understand trip patterns across locations

This project uses Exploratory Data Analysis (EDA) to extract meaningful insights from taxi trip data.

Tech Stack
Python
Pandas
NumPy
Matplotlib / Seaborn
Jupyter Notebook

 Dataset
Source: NYC Taxi Trip Data
Contains information such as:
Pickup & drop-off locations
Trip duration
Fare amount
Passenger count
Timestamps

 Approach
1. Data Preparation
Processed monthly data, performed stratified sampling, merged datasets, and reduced to 300K records stored in Parquet format.

2. Data Cleaning
Handled missing values
combined duplicate columns
removed outliers

3. Feature Engineering
Extracted:
Hour, day, and month from timestamps
Trip duration
Created derived features for better analysis

4. Exploratory Data Analysis (EDA)
Analyzed trip distribution over time,passenger behaviour.
Studied fare and distance relationships
Identified peak demand hours and zones


5. Visualization
Used charts to identify trends and patterns

Core Analysis
- Temporal Trends: Identified peak demand during evening hours (5–7 PM), mid-week highs, and lower demand in late-night hours (2–5 AM).  
- Geospatial Analysis: Analyzed pickup/drop-off patterns across zones, highlighting high-demand commercial, transit, and airport areas.  
- Fare Insights: Examined relationships between fare, distance, and trip duration, including variation in fare per mile.  
- Passenger Behavior: Observed majority solo travelers, dominant credit card usage, and consistent trip patterns across time.  
- Operational Metrics: Identified congested routes, busiest zones, and differences in weekday vs weekend demand.  

Key Findings
- High-demand zones (e.g., business districts, airports) drive majority of trips.  
- Peak hours significantly impact taxi demand and availability.  
- Certain routes consistently experience congestion, increasing trip time.  
- Short trips yield higher fare per mile compared to long-distance trips.  
- Demand varies across weekdays, weekends, and late-night hours.  

Recommendations
- Position taxis in high-demand zones before peak hours to reduce wait times.  
- Optimize routing by avoiding congested routes to improve efficiency.  
- Adjust cab distribution dynamically based on time, day, and demand patterns.  
- Increase availability in active night-time and weekend zones.  
- Implement data-driven pricing based on demand, distance, and zone trends to maximize revenue.

📈 Visualizations


![Demand by Hour](outputs/busiest_hour.png)
![daily trends](outputs/day_trend.png)
![weekdays and weekends](outputs/weekday_weekend_hourly_traffic.png)
![monthly revenue trends](outputs/montly_revenue_trend.png)
![zones with high hourly pickups](outputs/houly_pickup_10_zone.png)
![zones with high hourly dropoff](outputs/hourly_dropoff_10zones.png)
![fare rates of different vendors](outputs/vendor_fare_dist.png)
![extra charges](outputs/extra_surcharge_trip_hours.png)
![extra charges pickup zone](outputs/extra_surchage_pickup_zones.png)
![extra charges dropoff zone](outputs/extra_surchage_pickup_zones.png)

Author
Karthika B

💻 GitHub: https://github.com/bkkarthika
🔗 LinkedIn: https://www.linkedin.com/in/karthika-b-534a2919/
📧 Email: bkkarthika@gmail.com
Acknowledgements
Dataset: NYC Taxi Trip Data
Learning Source: ML / GenAI Course