# OM 620 – Inventory Analytics & Safety Stock Project

This repository contains my work for **OM 620 Tools and Technologies for Business Analytics**, assignments which focused on exploring a simulated real-world inventory datasets and performing **data cleaning**, **data validation**, **SKU-level aggregation**, and **safety stock calculations** using both traditional and empirical methods.

My work has been combined into a single, well-documented notebook so any viewer can follow the workflow from raw data to cleaned dataset to actionable inventory insights.

---

## Repository Structure

```text
CSUSM-OM620-Projects/
│
├── data/
│   ├── meta_data.csv            # Data dictionary / field descriptions
│   └── transaction_data.csv     # Raw transactional dataset
│
├── notebooks/
│   └── Assignment Notebook.ipynb   # Combined Assignment 1 & 2 notebook
│
├── LICENSE
└── README.md                     # This file

---

## How to Run the Notebook

1. Open the `notebooks/Assignment Notebook.ipynb` file in Jupyter Notebook or VS Code.
2. Ensure you have the following Python packages installed:
   - pandas
   - numpy
   - scipy
   - jupyter
3. Run the notebook from top to bottom.  
   The markdown cells explain each step and the code cells reproduce the full workflow.


## Overview of Assignments 1 & 2

This project combines the full workflow from **Assignment 1** and **Assignment 2** into a single Jupyter notebook covering a complete analytical workflow from raw data ingestion through safety stock calculation.

The combined notebook walks through each step with detailed explanations and supporting code so that anyone can clearly understand what was done, why, and what was learned after running the code.

---

# Part 1 — Assignment 1: Data Cleaning, Formatting, and Exploration

### **1. Loading & Inspecting the Raw Transaction Data**

The notebook begins by loading `transaction_data.csv` and displaying:

- The shape of the dataset  
- The first few rows  
- The column names  

**Purpose:** To establish a baseline understanding of the raw dataset before making any modifications.

---

### **2. Question 1 — DataFrame Formatting**

This section identifies inconsistencies in column names and applies a standardized convention (snake_case).  

**Why this matters:**  
Consistent naming removes any non-traditional text formatting, reduces errors when referencing columns, and creates a uniform base for analysis.

---

### **3. Question 2 — Data Inspection**

Using `df.describe()` and direct inspection, this section identifies:

- Negative values  
- Suspicious outliers  
- Abnormal lead times  
- Possible input errors  

The markdown text explains:

- Why each issue is problematic  
- Whether it was corrected or left intact, and why  
- What assumptions were made  
- Where business/Supply Chain SME input would normally be required  

---

### **4. Question 3 — Handling Missing Values (NaNs)**

The notebook evaluates missing values **column by column**, then documents:

- The number of missing values  
- Whether they appear random or patterned  
- What action was taken (remove, impute, retain)  
- How I came to that conclusion  

**Why this matters:**  
Properly handling missing values ensures statistical reliability in downstream analysis.

---

### **5. Question 4 — Filtering for Relevant SKUs**

The dataset is filtered to the units **relevant for safety stock calculations**:

- `inventory_type == 'FG'` (Finished Goods)  
- `stocking_type == 'MTS'` (Make to Stock)  

The filtered dataset (`mts_df`) is then analyzed to determine:

- Number of unique SKUs  
- Number of manufacturing sites  
- Number of divisions  
- Top and bottom 10 transactions by order quantity  
- Top and bottom 10 transactions by total sales value  

**Purpose:** Focuses the analysis on items where safety stock is meaningful and actionable.

---

# Part 2 — Assignment 2: Safety Stock Analysis & SKU-Level Aggregation

### **6. Question 1 — Creating SKU-Level Aggregations**

The notebook aggregates data for each SKU, calculating:

- Minimum order quantity  
- Maximum order quantity  
- Average order quantity  
- Median order quantity  
- Variance of order quantity  
- Standard deviation  
- Average lead time  

**Why this matters:**  
These statistics are needed or very helpful for traditional safety stock formulas.

---

### **7. Question 2 — Safety Stock via Normal Distribution Approach**

Using z-scores for service levels **75%, 90%, and 95%**, the notebook applies:

\[
\text{Safety Stock} = z \times \sigma \times \sqrt{\text{Lead Time}}
\]

Markdown commentary explains:

- The purpose of service levels  
- The meaning behind each variable  
- How this formula relates to customer service goals  
- Why safety stock rises with higher uncertainty or longer lead times  

---

### **8. Question 3 — Safety Stock Distribution at 95% Service Level**

The notebook identifies:

- The SKU with the **highest** safety stock  
- The SKU with the **lowest** safety stock  
- The **average** safety stock across all SKUs  

This provides insight into:

- Which SKUs are most volatile  
- Which SKUs pose the highest stockout risk  
- System-wide inventory buffer requirements  

---

### **9. Extended Analysis — Empirical (Quantile-Based) Safety Stock**

In addition to the normal-distribution method, the notebook implements an **empirical safety stock** method using quantiles:

\[
\text{Safety Stock} = Q_{\text{service level}} - \mu
\]

This avoids the assumption of normally distributed demand and instead relies only on historical data.

The notebook:

- Computes empirical safety stock for 75%, 90%, 95%  
- Compares empirical results to the normal distibution model  
- Discusses when empirical methods may be more appropriate  

---

# Key Findings & Accomplishments

The following accomplishments were achieved:

### **Comprehensive Data Cleaning**
- Detected and corrected anomalies  
- Standardized column names  
- Investigated outliers  
- Addressed missing values with clear documentation  

### **Focused Data Preparation**
- Filtered to MTS Finished Goods  
- Identified SKU, division, and manufacturing site counts  
- Analyzed transaction behavior  

### **SKU-Level Behavioral Insights**
- Calculated essential demand statistics per SKU  
- Evaluated min, max, mean, median, variance, and standard deviation  

### **Safety Stock Calculations (two methods)**
- Normal-distribution-based safety stock  
- Empirical quantile-based safety stock  
- Comparison across service levels (75%, 90%, 95%)  

### **Risk Identification**
- Highlighted highest and lowest safety stock SKUs  
- Quantified average safety stock system-wide  

---

# Summary

This repository demonstrates a full, end-to-end analytical workflow:

**raw data to cleaned dataset to filtered SKU set to statistical analysis to safety stock insights**

