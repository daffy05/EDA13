# 🏨 Hotel Bookings — Data Cleaning, Feature Engineering & Outlier Detection

## 📌 Project Overview

This project focuses on data cleaning, feature engineering, cancellation analysis, and outlier detection using the **Hotel Bookings Dataset** (`hotel_bookings.csv`).

The main objective is to handle missing values, create new features related to stay duration and guest count, compare cancellation rates between hotel types, and identify outliers in booking lead time and average daily rate.

## 📂 Dataset Summary

- **Dataset:** `hotel_bookings.csv`
- **Notebook:** `task13.ipynb`
- **Missing Values:** Present in selected columns.

### 🔑 Key Columns

| Feature | Description |
|---|---|
| `hotel` | Hotel type (City Hotel / Resort Hotel) |
| `is_canceled` | Booking cancellation indicator (1 = Canceled, 0 = Not Canceled) |
| `lead_time` | Number of days between booking and arrival |
| `adr` | Average Daily Rate |
| `stays_in_week_nights` | Number of week nights booked |
| `stays_in_weekend_nights` | Number of weekend nights booked |
| `adults` | Number of adults |
| `children` | Number of children |
| `babies` | Number of babies |
| `country` | Guest country |
| `agent` | Booking agent ID |
| `company` | Company ID |

## 🛠️ Data Cleaning & Feature Engineering

The following operations were performed in `task13.ipynb`:

### 1. Data Inspection
- Displayed the first few rows using `head()`.
- Checked dataset dimensions using `shape`.
- Examined column names and data types using `info()`.
- Generated summary statistics using `describe()`.

### 2. Missing Value Handling

Handled missing values in the following columns:

| Column | Missing Value Replacement |
|---|---|
| `country` | `Unknown` |
| `agent` | `Unknown` |
| `company` | `Unknown` |
| `children` | `0` |

### 3. Total Stay (`total_stay`)

Created a new column by adding the number of week nights and weekend nights.

**Formula:**

`total_stay = stays_in_week_nights + stays_in_weekend_nights`

### 4. Total Guests (`total_guests`)

Created a new column to calculate the total number of guests in each booking.

**Formula:**

`total_guests = adults + children + babies`

## 📊 Cancellation Analysis

Grouped the dataset by `hotel` to compare cancellation rates between different hotel types.

### Analysis Performed

- Grouped bookings by hotel type.
- Calculated the mean of `is_canceled`.
- Multiplied the result by 100 to obtain the cancellation percentage.
- Displayed the results in a summary table.

**Output Columns:**
- Hotel Type
- Cancellation Percentage

This analysis helps compare booking cancellation patterns between City Hotels and Resort Hotels.

## 🔎 Outlier Detection

Used the **Interquartile Range (IQR) method** to identify outliers in numerical columns.

### IQR Method

A reusable function named `detect_outliers(data, column)` was created to detect outliers.

| Step | Formula |
|---|---|
| Q1 | First Quartile (25th percentile) |
| Q3 | Third Quartile (75th percentile) |
| IQR | Q3 − Q1 |
| Lower Bound | Q1 − 1.5 × IQR |
| Upper Bound | Q3 + 1.5 × IQR |

**Outlier Condition:**

- Values below the lower bound.
- Values above the upper bound.

### Columns Used for Outlier Detection

1. **`lead_time`** – Identifies unusually high or low booking lead times.
2. **`adr`** – Identifies unusual average daily rates.

The function displays:
- Q1 and Q3 values.
- IQR value.
- Lower and upper bounds.
- Total number of detected outliers.

## 🚀 How to Run the Notebook

1. Clone this repository or download the project files.
2. Open `task13.ipynb` using Google Colab or Jupyter Notebook.
3. Upload `hotel_bookings.csv` to the working directory.
4. Install the required libraries if they are not already installed:

```bash
pip install pandas numpy matplotlib seaborn
```

5. Run all notebook cells in order.
6. View the cleaned dataset, newly created features, cancellation analysis, and outlier detection results.

## 📁 Project Files

| File Name | Description |
|---|---|
| `task13.ipynb` | Jupyter Notebook containing data cleaning, feature engineering, cancellation analysis, and outlier detection |
| `hotel_bookings.csv` | Original hotel bookings dataset |

## 🧰 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## ✅ Conclusion

This project demonstrates data preprocessing, missing value handling, feature engineering, cancellation rate analysis, and outlier detection using Python.

The newly created features and analysis help understand hotel booking patterns, guest distribution, cancellation rates, and unusual values in booking data.
