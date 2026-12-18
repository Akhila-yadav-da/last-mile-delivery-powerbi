# Last Mile Delivery Analytics (Power BI)

## Description
Interactive 6-page Power BI dashboard analyzing last mile delivery operations for Quick Route: delivery demand, customer order behaviour, delivery performance, driver and vehicle performance, and delivery problems. Dataset provided as part of a training program (not shared in this repo).

## Business Objectives
- Understand delivery demand by zone, service type and priority
- Understand customer order behaviour
- Evaluate delivery performance and success rate
- Analyze driver and vehicle performance
- Identify delivery problems and failed or rescheduled deliveries

## Tools Used
- Power BI (DAX measures, data modeling, interactive slicers)

## Key Metrics
- 3,000 orders worth 7.52M from 400 customers
- Average order value: 2,507.47
- 3,500 deliveries, success rate 73.74%
- Average delivery duration: 47.19 minutes
- 80 drivers (43.75 deliveries per driver) and 50 vehicles (70 deliveries per vehicle)

## Key Insights
- 73.7% of 3,500 deliveries were completed. The other 26.3% were Rescheduled (318, 9.1%), Pending (306, 8.7%) and Failed (295, 8.4%).
- Rescheduled is the biggest problem group, bigger than Failed.
- Individual customers placed 68.33% of orders and Business customers 31.67%. Each customer placed 7.5 orders on average.
- Order volume grew from 2022 to 2024.
- Only 4.7% of deliveries (165) needed more than one attempt. Average attempts per delivery is 1.05.
- Problem deliveries show an upward trend over time.

## Recommendations
- Reduce rescheduled deliveries with delivery slot confirmation and customer notifications.
- Focus on zones with the highest number of problem deliveries (such as ZONE0005, ZONE0013, ZONE0014).
- Keep first-attempt delivery success high through route planning and driver support.
- Monitor the rising trend of problem deliveries monthly.

## Dashboard Screenshots

### Delivery Demand
![Delivery Demand](01_delivery_demand.png)

### Customer Order Behaviour
![Customer Order Behaviour](02_customer_behaviour.png)

### Delivery Performance
![Delivery Performance](03_delivery_performance.png)

### Driver and Vehicle Performance
![Driver and Vehicle Performance](04_driver_vehicle_performance.png)

### Delivery Problems
![Delivery Problems](05_delivery_problems.png)

## Files
- Last_Mile_Delivery.pbix: Power BI report 

## Author
Akhila Yadav
