# IoT-Driven Inventory Management and Demand Forecasting Optimization Using Machine Learning

Bachelor's thesis project developed at Savonia University of Applied Sciences.

## Project overview

This project develops and evaluates a laboratory-scale IoT inventory-management prototype that combines:

- RFID-based item identification
- weight, distance, temperature and humidity sensing
- ESP32-S3 data acquisition
- MQTT communication
- Raspberry Pi 5 edge processing
- SQLite inventory storage
- demand-data generation
- machine-learning demand forecasting
- forecast-driven reorder decisions

The physical prototype was tested using real sensor readings and RFID events. Because the prototype produced only a short history of real inventory transactions, synthetic and Finland-oriented semi-synthetic demand data were used for the forecasting and inventory-policy experiments.

## Main hardware

- ESP32-S3
- Raspberry Pi 5
- RC522 RFID reader
- 10 kg TAL220 load cell
- HX711 load-cell amplifier
- ultrasonic distance sensor
- DHT22 temperature and humidity sensor
- breadboard and jumper wires

## Software environment

The Raspberry Pi implementation uses Python and SQLite.

Main Python packages include:

```text
paho-mqtt
pandas
numpy
scikit-learn
matplotlib
```

The ESP32-S3 firmware was developed using the Arduino IDE.

## Project structure

A typical repository structure is:

```text
IoT-driven-inventory-management-and-forecasting-repo/
│
├── Firmware/
│   └── Arduino/
│       └── 14_All_Sensors_MQTT.ino
│
├── Software/
│   └── RaspberryPi/
│       ├── 05_Inventory_State_Logic.py
│       ├── 06_Database_Init.py
│       ├── 07_Inventory_SQLite.py
│       ├── 08_Database_Verification.py
│       ├── 09_Database_Schema_V2.py
│       ├── 10_Register_Simulated_Item.py
│       ├── 11_Multi_Quantity_Simulation.py
│       ├── 12_RealTime_MultiQuantity.py
│       ├── 13_Telemetry_Dataset_Logger.py
│       ├── 14_Inventory_Demand_Dataset.py
│       ├── 15_Daily_Demand_Aggregation.py
│       ├── 16_Synthetic_Demand_Dataset.py
│       ├── 17_Demand_Feature_Engineering.py
│       ├── 18_Demand_Model_Comparison.py
│       ├── 19_TimeSeries_CrossValidation.py
│       ├── 20_Forecast_Visualization.py
│       ├── 21_Model_Performance_Visualization.py
│       ├── 22_Future_Demand_Forecast.py
│       ├── 23_Reorder_Recommendation.py
│       ├── 24_Reorder_Policy_Validation.py
│       ├── 25_Final_System_Evaluation.py
│       ├── 26_Finland_Market_Simulation.py
│       ├── 27_Finland_Market_Feature_Engineering.py
│       ├── 28_Finland_Model_Comparison.py
│       ├── 29_Q4_Blind_Scenario.py
│       ├── 29B_Q4_Recursive_Forecast.py
│       ├── 29C_Q4_Forecast_Evaluation.py
│       ├── 30_Inventory_Policy_Simulation.py
│       ├── 30B_Inventory_Policy_Analysis.py
│       └── 31_Final_Technical_Evaluation.py
│
├── Dataset/
│   └── generated datasets and evaluation outputs
│
├── Documentation/
│   └── Logs/
│       └── final_technical_evaluation.txt
│
└── README.md
```

## Execution sequence

The software was developed and tested progressively.

### 1. Inventory-state and database implementation

```bash
python3 05_Inventory_State_Logic.py
python3 06_Database_Init.py
python3 07_Inventory_SQLite.py
python3 08_Database_Verification.py
python3 09_Database_Schema_V2.py
python3 10_Register_Simulated_Item.py
python3 11_Multi_Quantity_Simulation.py
python3 12_RealTime_MultiQuantity.py
```

These scripts implement and validate the inventory-state logic, SQLite database, persistent inventory storage and multi-item behaviour.

### 2. Telemetry and demand-data generation

```bash
python3 13_Telemetry_Dataset_Logger.py
python3 14_Inventory_Demand_Dataset.py
python3 15_Daily_Demand_Aggregation.py
```

These scripts collect telemetry, export inventory transactions and aggregate stock-out events into daily demand.

### 3. Baseline forecasting workflow

```bash
python3 16_Synthetic_Demand_Dataset.py
python3 17_Demand_Feature_Engineering.py
python3 18_Demand_Model_Comparison.py
python3 19_TimeSeries_CrossValidation.py
python3 20_Forecast_Visualization.py
python3 21_Model_Performance_Visualization.py
python3 22_Future_Demand_Forecast.py
```

This stage validates the initial machine-learning forecasting workflow using a synthetic demand dataset.

### 4. Forecast-driven reorder logic

```bash
python3 23_Reorder_Recommendation.py
python3 24_Reorder_Policy_Validation.py
python3 25_Final_System_Evaluation.py
```

These scripts connect the demand forecast with reorder-point and target-stock calculations and validate the integrated baseline workflow.

### 5. Finland-oriented semi-synthetic forecasting experiment

```bash
python3 26_Finland_Market_Simulation.py
python3 27_Finland_Market_Feature_Engineering.py
python3 28_Finland_Model_Comparison.py
```

The Finland-oriented scenario contains calendar effects, seasonality, holidays, Christmas, Black Friday, promotions, scenario-based market context, random variation and hidden demand shocks.

The generated demand is semi-synthetic and must not be interpreted as real Finnish retail sales data.

### 6. Blind Q4 forecasting experiment

```bash
python3 29_Q4_Blind_Scenario.py
python3 29B_Q4_Recursive_Forecast.py
python3 29C_Q4_Forecast_Evaluation.py
```

The blind Q4 experiment covers:

```text
1 October 2026 – 31 December 2026
```

for a total of:

```text
92 days
```

`29B_Q4_Recursive_Forecast.py` generates the forecast recursively. After each daily prediction, the predicted value is added to the temporary demand history so that lag and rolling features for the following day can be calculated without using future actual demand.

The completed forecast is saved before the hidden Q4 demand values are opened for evaluation.

### 7. Inventory-policy simulation

```bash
python3 30_Inventory_Policy_Simulation.py
python3 30B_Inventory_Policy_Analysis.py
```

Nine policies are evaluated using:

```text
Lead times:
2 days
3 days
5 days

Safety-stock coverage:
1 day
2 days
3 days
```

The evaluation includes:

- fill rate
- stockout days
- lost demand
- average on-hand inventory
- number of replenishment orders
- total units ordered

## Final technical validation

The final validation is executed using:

```bash
python3 31_Final_Technical_Evaluation.py
```

This checks that the main experimental outputs exist and are internally consistent, including:

- Finland-oriented demand dataset
- engineered machine-learning features
- cross-validation model summary
- independent holdout results
- complete 92-day recursive Q4 forecast
- Q4 forecast evaluation
- nine inventory-policy simulations
- inventory-policy trade-off analysis

The final evaluation completed with:

```text
PASS: 20
WARNINGS: 0
FAILURES: 0
```

## Raw execution log

A raw technical-evaluation log is stored in:

```text
Documentation/Logs/final_technical_evaluation.txt
```

To capture a fresh execution log of the recursive Q4 forecasting script, the following command can be used:

```bash
python3 29B_Q4_Recursive_Forecast.py | tee q4_recursive_forecast_log.txt
```

To capture the final technical evaluation:

```bash
python3 31_Final_Technical_Evaluation.py | tee final_technical_evaluation.txt
```

## Main forecasting results

Random Forest was selected based on the lowest average MAE across five chronological cross-validation folds.

The final 92-day Q4 forecast achieved approximately:

```text
MAE: 1.630
RMSE: 2.075
WAPE: 9.38%
Mean bias: -0.935
Actual total demand: 1599
Forecast total demand: 1513
```

These results apply only to the controlled semi-synthetic demand environment used in the thesis.

## Inventory-policy results

Two days of safety-stock coverage achieved a 100% fill rate for all tested lead times.

The balanced prototype policy used:

```text
Lead time: 3 days
Safety stock: 2 days
Fill rate: 100%
Average on-hand inventory: 51.65 units
Replenishment orders: 23
```

The balanced score is a prototype comparison measure and should not be interpreted as a commercial cost optimum.

## Data transparency

The project uses three different data categories:

### Physical prototype data

Real measurements collected from the prototype, including:

- RFID events
- weight
- distance
- temperature
- humidity
- inventory transactions

### Synthetic data

Used during the initial forecasting-pipeline development.

### Semi-synthetic data

Used for the Finland-oriented forecasting and inventory-policy experiments.

Generated demand values are clearly separated from real sensor and RFID observations.

Generator-only variables such as hidden demand shocks and random demand noise are excluded from the machine-learning feature set to prevent future-information leakage.

## Reproducibility

To reproduce the main advanced experiment, run the scripts in this order:

```bash
python3 26_Finland_Market_Simulation.py
python3 27_Finland_Market_Feature_Engineering.py
python3 28_Finland_Model_Comparison.py
python3 29_Q4_Blind_Scenario.py
python3 29B_Q4_Recursive_Forecast.py
python3 29C_Q4_Forecast_Evaluation.py
python3 30_Inventory_Policy_Simulation.py
python3 30B_Inventory_Policy_Analysis.py
python3 31_Final_Technical_Evaluation.py
```

The Q4 forecast must be completed and saved before the hidden realized-demand dataset is used for evaluation.

## Important limitations

This repository represents a laboratory-scale thesis prototype.

The results should not be interpreted as production-level or commercial validation because:

- only a limited amount of real transaction history was collected;
- the long-term forecasting experiment used semi-synthetic demand;
- one physical RFID tag and one simulated identifier were used in the multi-item test;
- supplier lead times were deterministic;
- supplier capacity was assumed to be unlimited;
- real holding, ordering, transportation and shortage costs were not included;
- the public MQTT broker was used only for development and testing.

## Author

**Md Mahfuzur Rahaman**

Bachelor's Degree Programme in Information Technology  
Savonia University of Applied Sciences  
2026

## Thesis

**IoT-Driven Inventory Management and Demand Forecasting Optimization Using Machine Learning**
