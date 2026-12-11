# E-Commerce Sales Dashboard

An interactive **Power BI dashboard** for exploring e-commerce sales performance using order-level and product-level data. The project includes the Power BI report, its two CSV source files, and a background image used in the report design.

## Project Overview

The dashboard is built around an e-commerce dataset covering **1 January 2018 to 31 December 2018**. It combines order information with transaction details to support analysis across sales, profit, product categories, payment methods, customers, and geographic locations.


https://github.com/user-attachments/assets/722340f7-916c-4a82-a535-314bbd50c964


## Files Included

| File | Description |
|---|---|
| `Ecommerce Dashboard.pbix` | Power BI report file |
| `Details.csv` | Transaction details such as amount, profit, quantity, category, sub-category, and payment mode |
| `Orders.csv` | Order information such as order date, customer name, state, and city |
| `dark-gradient.jpg` | Background image asset used by the report |

## Dataset Details

### `Details.csv`

Contains 1,500 transaction-detail rows and the following columns:

| Column | Description |
|---|---|
| `Order ID` | Identifier used to associate transaction details with an order |
| `Amount` | Transaction amount |
| `Profit` | Profit recorded for the transaction |
| `Quantity` | Number of units |
| `Category` | Product category |
| `Sub-Category` | Product sub-category |
| `PaymentMode` | Payment method used |

### `Orders.csv`

Contains 500 order records and the following columns:

| Column | Description |
|---|---|
| `Order ID` | Unique order identifier |
| `Order Date` | Date on which the order was placed |
| `CustomerName` | Customer name |
| `State` | Customer's state |
| `City` | Customer's city |

Both files contain an `Order ID` field and can be related using that field in Power BI. The supplied data contains 500 distinct order IDs in each file.

## Dashboard Analysis

The available data supports analysis of:

- **Sales and amount:** examine transaction value across the dataset.
- **Profit:** compare profit across product categories, sub-categories, and other dimensions.
- **Quantity:** understand the volume of products sold.
- **Product performance:** explore category and sub-category contributions.
- **Payment methods:** compare COD, EMI, credit card, debit card, and UPI transactions.
- **Customer analysis:** explore orders by customer.
- **Geographic analysis:** examine order distribution by state and city.
- **Time-based analysis:** explore order activity across the 2018 date range.

The exact visuals and filters are available in the `.pbix` report.

## Tools and Technologies

- **Microsoft Power BI Desktop** — report development and data visualization
- **CSV** — source data format

## Getting Started

1. Download or clone this repository.
2. Install [Microsoft Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop).
3. Open `Ecommerce Dashboard.pbix` in Power BI Desktop.
4. If Power BI asks for the source files, update the data-source paths to the local copies of `Details.csv` and `Orders.csv`.
5. Refresh the data if required.
6. Explore the report using its available visuals, slicers, and filters.

## Data Relationship

Use the common `Order ID` column to connect the two tables:

- `Orders[Order ID]`
- `Details[Order ID]`

The order table contains one row per order, while the details table can contain transaction-detail records associated with an order. Configure the relationship in Power BI according to the model in the supplied report.

## Repository Structure

```text
Project-1/
├── Ecommerce Dashboard.pbix
├── Details.csv
├── Orders.csv
├── dark-gradient.jpg
└── README.md
```

## Notes

- The dataset represents the 2018 period included in the supplied CSV files.
- Keep the CSV files available when refreshing the Power BI report.
- The dashboard's calculations and visual design are defined in the Power BI file.

## Author

**Ankit Kumar Sahoo**

---

If you find this project useful, feel free to star the repository.

