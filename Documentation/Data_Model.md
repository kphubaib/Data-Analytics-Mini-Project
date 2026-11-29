# Data Model

## Model Design

A Star Schema model was implemented to improve report performance and simplify analysis.

### Fact Table

#### Chocolate_Sales_in_2022–2023

Contains transaction-level sales data.

Columns include:

- Order_ID
- Product
- Country
- Channel
- Salesperson
- Order_Date
- Amount
- Marketing_Spend
- Boxes_Shipped

---

## Date Table

```DAX
Date Table =
CALENDAR(
    MIN('Chocolate_Sales_in_2022–2023'[Order_Date]),
    MAX('Chocolate_Sales_in_2022–2023'[Order_Date])
)
```

Additional attributes created:

- Year
- Quarter
- Month
- Month Number
- Month Start
- Day Name
- Year Month

---

## Dimension Tables

### Product

```DAX
Product =
DISTINCT('Chocolate_Sales_in_2022–2023'[Product])
```

### Country

```DAX
Country =
DISTINCT('Chocolate_Sales_in_2022–2023'[Country])
```

### Channel

```DAX
Channel =
DISTINCT('Chocolate_Sales_in_2022–2023'[Channel])
```

### Salesperson

```DAX
Salesperson =
DISTINCT('Chocolate_Sales_in_2022–2023'[Salesperson])
```

---

## Relationships

| Dimension Table | Fact Table Column | Relationship |
|----------|----------|----------|
| Product | Product | 1 : * |
| Country | Country | 1 : * |
| Channel | Channel | 1 : * |
| Salesperson | Salesperson | 1 : * |
| Date Table | Order_Date | 1 : * |

The model follows a Star Schema design where dimension tables are connected to the central fact table through one-to-many relationships.
