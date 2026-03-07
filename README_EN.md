# Parking Tariff Potential Analysis Dashboard

A **Streamlit**-based dashboard for classifying parking tariff potential using a **Random Forest** algorithm, featuring a progressive tariff system and an interactive map visualization.

---

## Description

This application analyzes parking data from multiple location points to classify tariff potential (Low / Medium / High) for motorcycles and cars. The progressive tariff system automatically adjusts rates based on the time of day and the potential class predicted by the model.

---

## Key Features

| Page | Features |
|------|----------|
| **Data Table** | View raw data and cleaned/pre-processed data |
| **Visualization** | Vehicle load vs. time charts, revenue distribution, correlation heatmap, 24-hour line chart |
| **Modeling** | Random Forest model training, accuracy report, confusion matrix, feature importance, manual prediction |
| **Map & Simulation** | Interactive parking location map (Folium), progressive tariff simulation per location point |

---

## Technologies Used

- **Python 3.10+**
- **Streamlit** – interactive web interface
- **scikit-learn** – Random Forest model
- **Pandas / NumPy** – data processing
- **Folium / streamlit-folium** – interactive map
- **Matplotlib / Seaborn** – chart visualization
- **openpyxl** – Excel file reading

---

## Installation

### 1. Clone / Download the repository

```bash
git clone <repository-url>
cd ParkingTariffProgressive
```

### 2. Create a virtual environment and install dependencies

Using `uv` (recommended):

```bash
uv venv
uv add -r requirements.txt
```

Or using `pip`:

```bash
python -m venv .venv
.venv\Scripts\activate       # Windows
source .venv/bin/activate    # macOS / Linux
pip install -r requirements.txt
```

### 3. Prepare the data file

Place the **`DataParkir_Fix.xlsx`** file in the project root directory. The Excel file must contain the following columns:

- `Location Point`, `Latitude`, `Longitude`
- `Number of Motorcycle (Weekday)`, `Number of Motorcycle (Weekend)`
- `Number of Car (Weekday)`, `Number of Car (Weekend)`
- `Peak/Moderate/Off-Peak Hours for Motorcycle/Car (Weekday/Weekend)` (8 hour columns)
- `Annual Parking Fee Revenue (Weekday – Motorcycles)`, etc. (4 revenue columns)

---

## Running the Application

```bash
streamlit run app.py
```

Once running, open your browser and navigate to: `http://localhost:8501`

---

## Project Structure

```
ParkingTariffProgressive/
├── app.py                  # Main Streamlit application
├── DataParkir_Fix.xlsx     # Data file (not included in repository)
├── requirements.txt        # Python dependencies
├── pyproject.toml          # Project configuration
├── test_data.py            # Data testing script
├── README.md               # Documentation (Bahasa Indonesia)
└── README_EN.md            # Documentation (English)
```

---

## Progressive Tariff Logic

Base tariff is classified according to the potential class predicted by the model:

| Class | Motorcycle Rate | Car Rate |
|-------|-----------------|----------|
| Low | Rp 1,000 | Rp 3,000 |
| Medium | Rp 2,000 | Rp 4,000 |
| High | Rp 3,000 | Rp 5,000 |

Progressive adjustments are applied after **09:00 AM**:
- **High** class → +Rp 1,000
- **Medium** class → +Rp 500
- **Low** class → no additional charge

---

## Hour Classification

| Category | Hour Range |
|----------|------------|
| Off-Peak | 00:00 – 06:00 and 22:00 – 24:00 |
| Peak | 09:00 – 17:00 |
| Moderate | 06:00 – 09:00 and 17:00 – 22:00 |

---

## Notes

- The model is retrained each time the application loads (with Streamlit caching).
- Data is automatically split into 80% training / 20% testing.
- Hour columns are converted from string format (e.g., `"07.00-09.00"`) to an average decimal value.
