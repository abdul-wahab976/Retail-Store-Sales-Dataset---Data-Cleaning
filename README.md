# Retail Store Sales Dataset - Data Cleaning

## Dataset Summary

This dataset contains 12,575 transactions from a retail store with the following columns:

* **Transaction ID**: Unique identifier for each transaction.
* **Customer ID**: Identifier for customers (multiple transactions per customer allowed).
* **Category**: Product category.
* **Item**: Product name.
* **Price Per Unit**: Price per unit of the item.
* **Quantity**: Number of units purchased.
* **Total Spent**: Total spent on the transaction.
* **Payment Method**: Payment type (Cash, Credit Card, Digital Wallet).
* **Location**: Online or In-store.
* **Transaction Date**: Date of transaction.
* **Discount Applied**: Whether a discount was applied.

## Issues Identified

1. **Null Values**:

   * `Item`: 1,213 nulls (\~9.6%)
   * `Price Per Unit`: 609 nulls (\~4.8%)
   * `Quantity`: 604 nulls (\~4.8%)
   * `Total Spent`: 604 nulls (\~4.8%)
   * `Discount Applied`: 4,199 nulls (\~33.4%)

2. **Outliers**:

   * `Total Spent` had mild outliers (max \~410).

3. **Data Types**:

   * `Quantity` was float.
   * `Transaction Date` was object; converted to datetime.

## Data Cleaning Steps

1. **Item Column**:

   * Dropped rows with null values.

2. **Price Per Unit**:

   * Imputed missing values with median price per Item.

3. **Quantity**:

   * Recalculated using `Total Spent / Price Per Unit` where possible.

4. **Total Spent**:

   * Recalculated as `Price Per Unit * Quantity`.
   * Mild outliers capped at upper bound using IQR method.

5. **Discount Applied**:

   * Filled nulls with `"Unknown"`.

6. **Data Types**:

   * `Quantity` ensured numeric type.
   * `Transaction Date` converted to datetime.

## Final Dataset

* Total rows after cleaning: 11,362
* All critical columns (`Item`, `Price Per Unit`, `Quantity`, `Total Spent`) are non-null.
* Outliers in `Total Spent` handled.
* Dataset ready for EDA, visualization, and modeling.

---

## Notes

* Business-valid high transactions are preserved; only statistical mild outliers are capped.
* Dataset is clean and structured for accurate analysis.
