## Kaplan-Meier Curve based on 
* Event: delay_event column
* Time-to-event: Time-to-first-delay column 

<img width="600" height="403" alt="image" src="https://github.com/user-attachments/assets/7df4a9d8-8202-404e-a9d4-5f80a46aa37e" />

X axis is the time in months until a customer experiences their first payment delay. 
Y axis is the probability has not yet experienced their first payment delay by time(t) where t is the value of the x axis. 

## What is the median survival time? 

The median survival time is the time at which the survival probability first falls below 50%. In this dataset, the median survival time did not fall below 50% within the 6 month observation period. The survival probability at 6 months is 66.44% which means about 66.44% of customers remain delay free at 6 months while 33.66% of customers have experienced at least 1 delay within the last 6 months. 
