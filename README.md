# Gratuity Valuation (DBO) in Python

An actuarial valuation of employee gratuity under Indian law, using the Projected Unit Credit (PUC) method. It estimates how much a company should set aside today for the gratuity it will owe its employees in future, and tests how the answer changes when assumptions change.

> All employee data and assumptions are made up, for illustration only.

## Method

- Gratuity = 15/26 × last monthly salary × years of service
- 5 years of service are needed to qualify (before retirement age)
- Benefit is capped at Rs 20 lakh (legal ceiling)
- For each future year, the model projects the salary, the probability that the employee leaves in that year, and the benefit
- Each expected benefit is multiplied by the share of service already earned, then discounted to today. The sum is the **Defined Benefit Obligation (DBO)**

## Assumptions

| Assumption | Value |
|---|---|
| Discount rate | 7% |
| Salary growth | 8% per year |
| Withdrawal (leaving) rate | 5% per year |
| Retirement age | 60 |
| Gratuity ceiling | Rs 20,00,000 |

## What the notebook does

1. Calculates the DBO for one employee
2. Calculates the DBO for 10 sample employees (total: Rs 4,395,422)
3. Tests sensitivity to the discount rate and salary growth
4. Projects expected payments by year (cash flows) and the service cost
5. Builds a one-year roll-forward: opening DBO + service cost + interest cost − benefits paid = closing DBO
6. Checks the roll-forward by re-valuing the employees one year later (both give Rs 4,622,566)

## Results

| Item | Rs |
|---|---|
| Opening DBO | 4,395,422 |
| Service cost | 280,528 |
| Interest cost | 327,316 |
| Benefits paid | (380,700) |
| Closing DBO | 4,622,566 |

![Expected payments by year](expected_payments_by_year.png)

*Expected gratuity payments by year. The spikes are retirement years, and the largest is limited by the Rs 20 lakh ceiling.*

![Sensitivity of total DBO](dbo_sensitivity_heatmap.png)

*Total DBO under different discount rates and salary growth rates. The DBO is more sensitive to the discount rate than to salary growth.*

## How to run

Open `gratuity_dbo_valuation.ipynb` in Google Colab (or Jupyter) and run the cells from top to bottom. It needs `pandas` and `matplotlib`.

## Possible extensions

- Add a mortality decrement and age-dependent withdrawal rates
- Round service to full years, as Indian law does for part-years over 6 months
- Net plan assets against the DBO
- Rebuild the valuation in Excel
