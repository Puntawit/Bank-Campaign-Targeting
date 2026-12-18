# Bank Campaign Targeting

Given a budget to contact 10% of campaign records, which ranking method finds the most term deposit subscribers? This project compares logistic regression with uniform random selection and a business rule that prioritizes records with a successful previous campaign.

## Data and evaluation

The project uses `bank-additional-full.csv`, a set of 41,188 date-ordered records from historical phone campaigns at a Portuguese bank. A positive label (`y = yes`) means the client subscribed to a term deposit. [UCI Bank Marketing dataset](https://archive.ics.uci.edu/dataset/222/bank%2Bmarketing)

The notebook uses a chronological 70% / 15% / 15% train, validation, and test split. It uses client attributes and prior campaign history as inputs, fits the one-hot encoder on train, and ranks validation and test records by their predicted probability of subscription. Logistic regression with `C=10` achieved 24.80% Precision@10% on validation, compared with 17.50% for the business rule.

## Test results

Each method had a budget of 617 records, rounded down from 10% of the 6,179 test records. Precision@10% is the share of selected records with a subscription. Lift@10% divides that precision by the overall test subscription rate of 38.45%. The random row reports expected values under uniform selection.

| Method | Records selected | Subscriptions found | Precision@10% | Lift@10% |
| --- | ---: | ---: | ---: | ---: |
| Random selection (expected) | 617 | 237.25 | 38.45% | 1.00× |
| Previous-campaign success first | 617 | **437** | **70.83%** | **1.84×** |
| Logistic regression (`C=10`) | 617 | 414 | 67.10% | 1.74× |

### Why the business rule won on test

In validation, only 152 records had a successful previous campaign. The test set had enough of these records to fill all 617 spots, and about 70% of that group subscribed. Logistic regression picked some records from other groups and found 414 subscribers. The business rule found 437, or 23 more with the same budget.

These results show how well each method ranked past records. A separate study would be needed to measure how many extra subscriptions the calls caused.
