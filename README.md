# 5G-Network-Performance-Analysis
End-to-end 5G network performance analysis using Python: data cleaning, KPI dashboard and insights on speed, latency and connection stability.
# 5G Network Performance Analysis

An end-to-end data cleaning and exploratory analysis project on a 5G network performance dataset, built with Python, pandas and Jupyter Notebook.

## Project Overview

5G networks promise higher speeds, lower latency and more reliable connections, but real-world performance varies by location, carrier, frequency band and device. This project analyses 5G network measurements to identify the key factors affecting user experience, such as download/upload speed, latency and connection stability, and to compare performance across locations, carriers, frequency bands and devices, so that underperforming areas can be identified and service quality improved.

## Primary Objectives

1. **Clean and prepare the data:** handle missing values, duplicates, inconsistent labels, wrong data types and outliers in the raw 5G dataset.
2. **Compare network performance:** measure average download speed, upload speed, latency and jitter across carriers and locations.
3. **Analyse the impact of signal and congestion:** examine how signal strength and network congestion affect speed and dropped connections.
4. **Evaluate technology and devices:** compare performance across network types, frequency bands and device models.
5. **Identify problem areas and insights:** study the effect of handovers, battery level and temperature on connection stability, and highlight underperforming carriers and locations with recommendations.

## Dataset

The raw dataset (`5G_Network_Data_Raw.csv`) contains **51,000 rows and 22 columns**, with typical real-world data problems: missing values, duplicate rows, inconsistent category spellings, mixed date formats, units stored inside numeric values (such as "Mbps" and "ms"), impossible values and an empty column.

After cleaning, the dataset has **49,850 rows and 21 columns**, which grows to 30 columns after feature engineering.

> The dataset is a simulated/practice dataset created for learning data cleaning and analysis. It does not represent measurements from any real network.

### Column Description

| Column | Data Type | Description |
|---|---|---|
| Timestamp | datetime | Date and time the measurement was recorded |
| Location | category | City where the measurement was taken (San Francisco, New York, Tokyo, Berlin, Delhi, Mumbai, Chennai, Kolkata) |
| Signal Strength (dBm) | float | Received signal strength in dBm. Closer to 0 means a stronger signal |
| Download Speed (Mbps) | float | Speed of data received by the device |
| Upload Speed (Mbps) | float | Speed of data sent from the device |
| Latency (ms) | float | Time delay for data to travel and respond. Lower is better |
| Jitter (ms) | float | Variation in latency. Lower means a steadier connection |
| Network Type | category | 4G, 5G NSA (non-standalone) or 5G SA (standalone) |
| Device Model | category | iPhone 14, Pixel 7, Galaxy S23, GT 7, Nord 4 |
| Carrier | category | AT&T, Verizon, T-Mobile, Airtel, Jio, Vi, BSNL |
| Band | category | Frequency band: n28, n41, n78, n258, n260 |
| Battery Level (%) | int | Device battery percentage |
| Temperature (°C) | float | Device temperature |
| Connected Duration (min) | int | How long the device stayed connected in the session |
| Handover Count | int | Number of times the device switched between cell towers |
| Data Usage (MB) | float | Data consumed during the session |
| Video Streaming Quality | int | Streaming quality rating from 1 (poor) to 5 (best) |
| VoNR Enabled | bool | Whether Voice over New Radio was enabled |
| Network Congestion Level | category | Low, Medium or High |
| Ping to Google (ms) | float | Round-trip time to Google's servers |
| Dropped Connection | bool | Whether the connection dropped during the session |

## Methodology

### 1. Data Inspection
Checked shape, data types, duplicates, missing values (count and percentage) and column names.

### 2. Data Cleaning
- Standardised column names and removed the empty `Unnamed: 21` column
- Removed 756 exact duplicate rows (more appeared once text labels were standardised)
- Parsed mixed timestamp formats into a single datetime column
- Removed units from numeric columns and converted them to numbers
- Standardised location, network type, carrier, device model, band and congestion labels
- Converted mixed Yes/No/True/False/1/0 values to booleans
- Set impossible values (for example battery above 100%) to missing
- Handled missing values: dropped rows with no timestamp, filled numeric columns with the median and categorical columns with the mode or `Unknown`

### 3. Feature Engineering
- Time features: `Date`, `Year`, `Month`, `Day`, `Hour`
- `Dropped Connection Flag` and `VoNR Enabled Flag` (0/1)
- `Signal Category`: Very Weak, Weak, Fair, Good, Excellent
- `Total Latency (ms)`: latency plus ping to Google

### 4. Outlier Handling
Detected outliers with the IQR method and visualised them with boxplots. Extreme values were capped (not deleted), so the dataset kept all 49,850 rows.

### 5. Export
The cleaned dataset is saved as `5G_Network_Data_Cleaned.csv`.

## Tools and Libraries

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

## Repository Structure

```
5g-network-performance-analysis/
├── 5G_Network_Performance_Analysis.ipynb   # Main notebook
├── 5G_Network_Data_Raw.csv                 # Raw (uncleaned) dataset
├── 5G_Network_Data_Cleaned.csv             # Cleaned dataset
└── README.md
```

## How to Run

1. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook 5G_Network_Performance_Analysis.ipynb
   ```
2. Make sure `5G_Network_Data_Raw.csv` is in the same folder as the notebook, then run all cells.

## Project Status

- [x] Data inspection
- [x] Data cleaning
- [x] Feature engineering
- [x] Outlier handling
- [ ] Exploratory analysis and visualisations (carrier, location, band, device, signal and congestion comparisons)
- [ ] Key findings and recommendations

## Author

**Nazareen Mahamood F**


