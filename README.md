# Landing Page A/B Test: Toy Store E-Commerce

## Question
Did the new landing page (/lander-1) reduce bounce rate compared with /home?

## Data
Website sessions and pageviews from the Maven Analytics Toy Store E-Commerce dataset (guided project).

## Method
- Filtered to gsearch nonbrand traffic before 28 July 2012
- Started the comparison at the first /lander-1 pageview
- Defined a bounce as a session with only one pageview
- Built a 95% confidence interval for the difference in bounce rates (Excel)

## Results
| Page | Sessions | Bounced | Bounce rate |
|---|---|---|---|
| /home | 2,261 | 1,319 | 58.3% |
| /lander-1 | 2,316 | 1,233 | 53.2% |

Difference: 5.1 points (95% CI: 2.2 to 8.0)

![Results](results.png)

## Recommendation
Use /lander-1 for gsearch nonbrand traffic, then check whether it also improves conversion to orders.
