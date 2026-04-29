# Data Immersion & Wrangling – Superstore Dataset

## 📌 Objective
The objective of this task was to perform data acquisition, cleaning, transformation, and preparation of a retail sales dataset to make it analysis-ready using Python and Pandas.

---

## 📂 Dataset Overview
- **Dataset Name:** Superstore Orders  
- **Rows:** 51,290  
- **Columns:** 21  
- **Description:** The dataset contains global retail transactions including order details, customer information, product categories, financial metrics, and shipping data.

---

## 🔍 Data Quality Assessment
Initial profiling of the dataset revealed:
- ✅ No missing values
- ✅ No duplicate rows
- ⚠️ Data type inconsistencies:
  - `order_date` and `ship_date` were stored as object type
  - `sales` column was stored as object instead of numeric

---

## 🧹 Data Cleaning Performed
- Converted `order_date` and `ship_date` to datetime format
- Converted `sales` column to numeric type
- Standardized formatting across columns
- Verified data consistency after transformation

---

## 🛠️ Feature Engineering
New analytical features were created to improve business insights:

| Feature | Description |
|--------|-------------|
| `shipping_days` | Number of days between order and shipment |
| `profit_margin` | Profit divided by sales |
| `unit_price` | Sales divided by quantity |
| `order_year`, `order_month`, `order_quarter` | Time-based analysis fields |
| `loss_flag` | Identifies loss-making transactions |
| `discount_level` | Categorizes discount strategy (None / Low / Medium / High) |

---

## 📊 Outlier Assessment
Performed IQR-based outlier analysis on the `sales` column to identify extreme values for future analysis decisions.

---

## 📁 Project Structure
Superstore_Data_Wrangling
│
├── data
│ ├── SuperStoreOrders.csv
│ └── cleaned_superstore_data.csv
│
├── notebook
│ └── data_wrangling.ipynb
│
├── README.md
└── requirements.txt


---

## ⚙️ Tools & Libraries Used
- Python  
- Pandas  
- NumPy  
- Google Colab  

---

## ✅ Final Output
The cleaned and transformed dataset was exported as:

**`cleaned_superstore_data.csv`**

The dataset is now structured, consistent, and analysis-ready for business intelligence and data analytics use cases.

---

## 👤 MANTENA VASU DEVA RAJU
Prepared as part of the **Data Immersion & Wrangling Internship Task**.