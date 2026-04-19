# Comparative study of Kaplan-Meier analysis (KM Curve) for different categories in each of the 5 variables. 

* Education Level
* Sex
* Marriage Status
* Limit Balance 
* Age

## EDUCATION levels
p-value = 5.8*10^(-33)

p-value shows statistical significance, which means the time to first delay differs significantly across education groups. Among the education groups, Graduate school customers had the best repayment behavior with 69.49% 6 month survival probability and high school has the highest delay risk with a 6 month survival probability of 62.05%.

<img width="602" height="404" alt="image" src="https://github.com/user-attachments/assets/736de30d-35f6-4469-a30f-0353f7ab753a" />

## SEX
The log rank test significance of p-value = 1.24*10^(-6)

means time-to-first-delay differs significantly between males and females.
Female customers showed better repayment behavior, with a 6-month survival probability of 67.50%. Male customers had a lower survival probability of 64.82%, indicating a slightly higher risk of first payment delay.
The median survival time was infinite for both groups, meaning more than half of both male and female customers remained delay-free during the 6-month period.

<img width="618" height="415" alt="image" src="https://github.com/user-attachments/assets/fb8d69df-8c5a-40cf-b659-cb5edeb3f702" />

## MARRIAGE status
The log rank test found a p-value of 0.6214 

This means the time to first delay does not differ significantly across marriage status groups.
Married and Single customers had almost identical 6-month survival probabilities: 66.41% and 66.52%, respectively. The Other group had a lower survival probability of 63.16%, but it is a much smaller group.
The median survival time was infinite for all groups, meaning more than half of customers in every marriage category remained delay-free during the 6-month period.

<img width="688" height="462" alt="image" src="https://github.com/user-attachments/assets/7f2bf543-a5d1-48ab-b6d1-e7bbd98a3aff" />

## LIMIT_BAL - create 3 groups (low, medium, high)
The log-test rank is highly significant with a p-value of 4.56*10^(-287) 

This means time to first delay differs strongly across credit limit groups.
High Limit customers had the best repayment behavior, with the highest 6-month survival probability of 78.62%. Low Limit customers had the highest risk, with the lowest survival probability of 54.62%.
The median survival time was infinite for all groups, meaning more than half of customers in each credit-limit group remained delay-free during the 6-month period.

<img width="665" height="447" alt="image" src="https://github.com/user-attachments/assets/4ae2cc98-fe40-40e6-8cf1-e2510c484264" />

## Age
The log-test rank is significant with a p-value of 1.22*10^(-14)

This means time-to-first-delay differs significantly across age groups.
Customers aged 30–39 had the best repayment behavior, with the highest 6-month survival probability of 68.47%, followed closely by 40–49 at 68.10%.
The <30 and 50+ groups showed higher delay risk, with lower survival probabilities of 63.62% and 63.99%, respectively.
The median survival time was infinite for all groups, meaning more than half of customers in every age group remained delay-free during the 6-month period.

<img width="729" height="490" alt="image" src="https://github.com/user-attachments/assets/83840469-fe34-49b0-8b2b-db637e8b92f2" />
