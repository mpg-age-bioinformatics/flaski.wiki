# Survival Analysis

#### Survival Analysis Table

- **time:** Time of event/death
- **at_risk:** Number of people remaining in the study
- **censored:** Number of people removed from the study for reason other than event/death
- **observed:** Number of people for which the event/death was observed
- **removed:** censored + observed
- **entrance:** Number of people in the beginning of the study
- **KMestimate:** Kaplan-Meier Estimate for the event
- **lower_0.95:** Lower limit of 95% confidence interval of the KM estimate
- **upper_0.95:** Upper limit of 95% confidence interval of the KM estimate

The Survival Analysis Table is the concatenation of each of the above variables for all the different conditions.

#### Cox Proportional Hazard Table

