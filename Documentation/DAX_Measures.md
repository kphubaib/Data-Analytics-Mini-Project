# DAX Measures and Calculated Columns

## Calculated Columns

### Order Size

Purpose:
Categorize orders based on shipment quantity to simplify analysis.

```DAX
Order Size =
SWITCH(
    TRUE(),
    'Chocolate_Sales_in_2022–2023'[Boxes_Shipped] < 50,"Small",
    'Chocolate_Sales_in_2022–2023'[Boxes_Shipped] < 150,"Medium",
    "Large"
)
```

Used In:
- Product Analysis
- Order Distribution Analysis

---

### Price Category

Purpose:
Group products into price segments.

```DAX
Price Category =
SWITCH(
    TRUE(),
    'Chocolate_Sales_in_2022–2023'[Price_per_Box] < 5,"Normal",
    'Chocolate_Sales_in_2022–2023'[Price_per_Box] < 10,"Standard",
    "Premium"
)
```

---

### Discount Category

Purpose:
Analyze products based on discount ranges.

```DAX
Discount Category =
SWITCH(
    TRUE(),
    'Chocolate_Sales_in_2022–2023'[Discount_Pct] <= 5,"Low",
    'Chocolate_Sales_in_2022–2023'[Discount_Pct] <= 15,"Medium",
    "High"
)
```

---

### Marketing Category

Purpose:
Group marketing spend into categories.

```DAX
Marketing Category =
SWITCH(
    TRUE(),
    'Chocolate_Sales_in_2022–2023'[Marketing_Spend] < 50,"Low",
    'Chocolate_Sales_in_2022–2023'[Marketing_Spend] < 100,"Medium",
    "High"
)
```

---

# Measures

### Total Sales

Purpose:
Calculate total revenue generated.

```DAX
Total Sales =
SUM('Chocolate_Sales_in_2022–2023'[Amount])
```

---

### Total Orders

Purpose:
Count unique orders.

```DAX
Total Orders =
DISTINCTCOUNT('Chocolate_Sales_in_2022–2023'[Order_ID])
```

---

### Total Marketing

Purpose:
Calculate total marketing expenditure.

```DAX
Total Marketing =
SUM('Chocolate_Sales_in_2022–2023'[Marketing_Spend])
```

---

### Total Boxes Shipped

Purpose:
Calculate total quantity shipped.

```DAX
Total Boxes Shipped =
SUM('Chocolate_Sales_in_2022–2023'[Boxes_Shipped])
```

---

### Revenue Per Box

Purpose:
Measure average revenue generated per box shipped.

```DAX
Revenue Per Box =
DIVIDE(
    [Total Sales],
    [Total Boxes Shipped]
)
```

---

### Net Marketing Profit

Purpose:
Measure profit after marketing expenses.

```DAX
Net Marketing Profit =
[Total Sales] - [Total Marketing]
```

---

### Marketing ROI

Purpose:
Evaluate effectiveness of marketing spend.

```DAX
Marketing ROI =
DIVIDE(
    [Total Sales] - [Total Marketing],
    [Total Marketing]
)
```

---

### Average Discount

Purpose:
Measure average discount percentage.

```DAX
Avg Discount =
AVERAGE('Chocolate_Sales_in_2022–2023'[Discount_Pct]) / 100
```

---

### Average Price

Purpose:
Calculate average selling price per box.

```DAX
Avg Price =
AVERAGE('Chocolate_Sales_in_2022–2023'[Price_per_Box])
```
