# Olist E-Commerce Mini Project on Databricks

**Question:** Do late deliveries go together with lower customer review scores?

## Answer

Yes. Late orders score about 2 stars lower on average.

| Delivery result | Delivered orders | Average review score (1-5) |
|---|---|---|
| On time | 89,936 | 4.29 |
| Late | 6,534 | 2.27 |

## Steps

- **Bronze:** raw CSV files loaded as tables
- **Silver:** selected columns, correct data types, handled missing values
- **Gold:** `fact_orders`, one row per order with delivery result and average review score

## Decisions

- An order is "late" when it was delivered after the estimated date.
- Review scores are averaged per order, because some orders have more than one review.
- Orders without a delivery date are excluded from the delivery analysis.

## Limitations

This shows a relationship, not proof that delays alone cause low scores.

## Next steps

- Extend Gold layer to a star schema with product and customer dimensions
- Add English category names and monthly revenue
- Build a dashboard

## Tools

Databricks Free Edition, SQL

## Credits

Data: Brazilian E-Commerce Public Dataset by Olist, from Kaggle.
The project grew out of a SQL exercise at TechPro Academy.
