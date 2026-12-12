# ✈️ Airport Operations & Flight Delay Analysis (2019-2023)

## 1. Project Domain
**Domain: Aviation & Airport Operations Analytics**

This project comes under Airport Management domain. It focuses on airport operations - how flights are managed, why delays happen, and how airports and airlines can improve on-time performance and passenger experience.

In Airport Management, flight delays are one of the biggest problems. Delays cause passenger dissatisfaction, extra cost for airlines, congestion at airports, and pressure on ground staff.

## 2. About The Project
This project analyzes 5 years of US domestic flight data (2019-2023) to help airport managers understand:
- When delays happen more (month, day, time)
- Which airlines and airports have more delays
- What is the main reason for delay - Weather, Airline, Late Aircraft, Air System or Security
- How cancellations affect airport operations
- Airline performance.
- Airport performance.

## 3. About The Dataset

**Dataset Name:** Flight Delay Dataset 2019 - 2023

**Source:** US Department of Transportation, Bureau of Transportation Statistics (BTS) - Published on Kaggle

**Time Period Covered:** January 2019 to December 2023 - 5 Years of data

**What is this dataset?**
This dataset contains detailed records of US domestic flights for 5 years. Each row represents one single flight journey from one US airport to another US airport. It includes information about when the flight was supposed to leave / arrive, when it actually left / arrived, how much it was delayed, whether it was cancelled, and what was the reason for the delay.

**Why this dataset for Airport Management?**
Airport managers need this data to plan staff, gates, runway usage, and to reduce delays. By analyzing 5 years of data, we can find patterns that help in better airport operations and decision making.

**Dataset Covers:**
- Airlines: All major US airlines like American Airlines (AA), Delta (DL), United (UA), Southwest (WN), Alaska (AS), JetBlue (B6) etc.
- Airports: All major US domestic airports like ATL, LAX, JFK, ORD, DFW etc.
- Flight Types: Domestic flights only

## 4. Dataset Columns - After Cleaning

| Column Name | What It Indicates |
| --- | --- |
| YEAR | Year of the flight (2019-2023) |
| MONTH | Month of the flight (1-12) |
| DAY | Day of the month |
| DAY_OF_WEEK | Day of the week (1=Monday, 7=Sunday) |
| AIRLINE_NAME | Full name of the airline (e.g., American Airlines) |
| COUNTRY_CODE | Country code of the airline (e.g., US) |
| FLIGHT_NUMBER | Flight number |
| TAIL_NUMBER | Aircraft tail number |
| ORIGIN_AIRPORT | Departure airport code (e.g., JFK) |
| DESTINATION_AIRPORT | Arrival airport code (e.g., LAX) |
| CRS_DEP_TIME | Scheduled departure time |
| DEP_TIME | Actual departure time |
| DEP_DELAY | Departure delay in minutes (+ = late, - = early, 0 = On time) |
| DISTANCE | Distance between airports in miles |
| CRS_ARR_TIME | Scheduled arrival time |
| ARR_TIME | Actual arrival time |
| ARR_DELAY | Arrival delay in minutes (+ = late, - = early, 0 = On time) |
| CANCELLED | 1 = Flight cancelled, 0 = Not cancelled |
| CANCELLATION_REASON | Reason for cancellation (A=Airline, B=Weather, C=NAS, D=Security) - Blank = Operated |
| FLIGHT_STATUS | New Column - Operated / Cancelled |
| AIR_SYSTEM_DELAY | Delay due to Air System in minutes (Blank = 0) |
| SECURITY_DELAY | Delay due to Security in minutes (Blank = 0) |
| AIRLINE_DELAY | Delay due to Airline in minutes (Blank = 0) |
| LATE_AIRCRAFT_DELAY | Delay due to Late Aircraft in minutes (Blank = 0) |
| WEATHER_DELAY | Delay due to Weather in minutes (Blank = 0) |

## 5. Phase 1 - Data Cleaning

**1. Sample Selection:**
The original dataset contains approximately 3 million records covering US domestic flight operations from August 2019 to August 2023.
Due to Excel's worksheet row limitations and to make data preprocessing manageable, a smaller sample of the dataset was selected for this project.
Since the dates were mixed across different years in the dataset, I took the first 1000 rows for analysis.
The selected sample will be used for data cleaning, transformation, and visualization in Power BI.

**2. Split One Column Into Two Columns:**
- In the original dataset, Airline Name and Country Code were combined in a single column
- Example: `American Airlines - US`
- This single column was splitted into two separate columns for better analysis:
    - `AIRLINE_NAME` - Full name of the airline (e.g., American Airlines)
    - `COUNTRY_CODE` - Country code of the airline (e.g., US)
- Method Used: Excel Data -> Text to Columns -> Delimited by `-` / Space
- After splitting, both columns were trimmed and cleaned to remove extra spaces

**3. Deleted Unnecessary Columns (11 Columns):**
AIRLINE_DOT, DOT_CODE, FL_NUMBER, TAXI_OUT, TAXI_IN, WHEELS_OFF, WHEELS_ON, CRS_ELAPSED_TIME, ELAPSED_TIME, AIR_TIME, DIVERTED
- These columns were duplicate or not needed for dashboard

**4. Removed Duplicates:**
- Checked for duplicate rows in the dataset
- Method Used: Excel Data -> Remove Duplicates
- for ensuring each flight is counted only once and dashboard numbers are correct

**5. Time Format Conversion:**
- Original time was in HHMM format like 2100, 1352
- Converted 4 columns to proper Time format like 21:00, 13:52
- Columns cleaned: CRS_DEP_TIME, DEP_TIME, CRS_ARR_TIME, ARR_TIME

**6. Handled Blank Cells in Cancellation Reason - Created New Column FLIGHT_STATUS:**
- In original data, CANCELLATION_REASON was blank for most flights
- Blank does NOT mean missing data. Blank means the flight was Operated (Not Cancelled)
- Only cancelled flights have a code in CANCELLATION_REASON - A=Airline, B=Weather, C=NAS, D=Security
- So, a new column `FLIGHT_STATUS` was created for easy dashboard filtering:
    - If CANCELLED = 1 -> `Cancelled`
    - If CANCELLED = 0 / CANCELLATION_REASON is Blank -> `Operated`
- This makes it easy to count Operated vs Cancelled flights in dashboard

**Formula Used for FLIGHT_STATUS:**
=IF([@[CANCELLED]]=1,"Cancelled","Operated")

**7. Handled Blank Cells in Delay Reason Columns - Replaced Blank with 0:**
- Delay reason columns had many blanks:
    - AIR_SYSTEM_DELAY, SECURITY_DELAY, AIRLINE_DELAY, LATE_AIRCRAFT_DELAY, WEATHER_DELAY
- Blank here does NOT mean missing data. Blank means 0 minutes delay for that reason
- Example: If WEATHER_DELAY is blank, it means there was 0 minutes weather delay
- So all blanks in these 5 columns were replaced with 0
- Method Used: Select columns -> Find & Select -> Go To Special -> Blanks -> Type 0 -> Ctrl + Enter
- After this, total delay can be calculated correctly without blank errors

**8. Handled Blank Cells in DEP_DELAY and ARR_DELAY - Replaced Blank with 0:**
- DEP_DELAY and ARR_DELAY also had blank cells
- Blank means the flight had no delay recorded / flight was on time or cancelled
- For clean calculation of Average Delay and Total Delay in dashboard, all blanks were replaced with 0
**9. Blank Handling in Time Columns:**
- Blank in DEP_TIME / ARR_TIME kept as blank - these are cancelled flights, so no departure/arrival time
**10. Formula to Value:**
- Formulas converted to values using Paste Special > Values to avoid #REF! error

### Formulas Used for Time Conversion:

**For CRS_DEP_TIME:**
=IF([@[CRS_DEP_TIME]]="","",TIME(INT([@[CRS_DEP_TIME]]/100),MOD([@[CRS_DEP_TIME]],100),0))

**For DEP_TIME:**
=IF([@[DEP_TIME]]="","",TIME(INT([@[DEP_TIME]]/100),MOD([@[DEP_TIME]],100),0))

**For CRS_ARR_TIME:**
=IF([@[CRS_ARR_TIME]]="","",TIME(INT([@[CRS_ARR_TIME]]/100),MOD([@[CRS_ARR_TIME]],100),0))

**For ARR_TIME:**
=IF([@[ARR_TIME]]="","",TIME(INT([@[ARR_TIME]]/100),MOD([@[ARR_TIME]],100),0))

### How Time Formula Works:
- INT(Value/100) = Hour part. Example: INT(2100/100) = 21
- MOD(Value,100) = Minute part. Example: MOD(2100,100) = 0
- TIME(Hour, Minute, 0) = Converts to Excel Time
- IF(Value="","",...) = Keeps blank as blank for cancelled flights

After applying formula, columns were formatted as Time - 13:30 (HH:MM)
### Tool:Microsoft Excel

---

##  Phase 2: Dashboard Development in Power BI

In this phase, I transformed the cleaned dataset from Phase 1 into an interactive Power BI dashboard with 3 pages - Overview, Flight Delay Analysis, and Airport Performance Analysis.

###  1. DAX Measures Created

#### Equations Used:

Total Flights = COUNTA(flights_data[AIRLINE])

Cancelled Flights = CALCULATE(COUNTROWS(flights_data),flights_data[CANCELLED]=1)

Delayed Flights = CALCULATE(COUNTROWS(flights_data), flights_data[ARR_DELAY] >= 15)

Cancellation Rate = DIVIDE( CALCULATE(COUNTROWS(flights_data), flights_data[Cancelled] = 1),COUNTROWS(flights_data))

Avg Arrival Delay = AVERAGE(Flights[ArrDelay])

Avg Departure Delay = AVERAGE(Flights[DepDelay])

Most Cancelled Airline = 
TOPN(1, ADDCOLUMNS(VALUES(Flights[Airline]), "Count", [Cancelled Flights]), [Count])

Top Reason for Delay = 
TOPN(1, ADDCOLUMNS(VALUES(Flights[Cancellation Reason]), "Count", [Cancelled Flights]), [Count])


| Measure Name | Purpose |
| :--- | :--- |
| Total Flights | Total number of flights |
| Cancelled Flights | Total cancelled flights |
| Delayed Flights | Flights delayed > 15 mins |
| Cancellation Rate | % of cancelled flights |
| Avg Arrival Delay | Average arrival delay in mins |
| Avg Departure Delay | Average departure delay in mins |


### 2. Calculated Columns Created


| Column Name | Logic / Purpose |
| :--- | :--- |
| Day Name | Day name from FL_DATE - Monday, Tuesday etc. Used for Cancelled Flights by Day Name chart |
| MonthYear Sort | Year + Month in number format like 202308 - Used to sort Month-Year correctly |
| Month-Year | Month and Year together like Aug 2023 - Used for Line Chart trend |
| FlightNoText | Flight Number converted to Text - Used to show Most Delayed Flight card without sum |
| DEST_CITY (groups) | DEST_CITY grouped into Top Cities and Other - Used to group small cities together |

### 3. KPIs Created

| KPI | Value |
| :--- | :--- |
| Total Flights | 999 |
| Delayed Flights | 182 |
| Cancelled Flights | 27 |
| Cancellation Rate | 3% |
| Avg Arrival Delay | 3.89 mins |
| Most Cancelled Airline | Southwest Airlines Co. |
| Most Delayed Flight | 3615 |
| Top Reason for Delay | Carrier |

### 4. Charts Created

#### Page 1: Overview
- KPI Cards - Total Flights, Delayed Flights, Cancellation Rate, Cancelled Flights, Avg Arrival Delay
- Donut Chart - Flights by Cancellation Code
- Bar Chart - Total Flights by Airline
- Cards - Most Cancelled Airline, Most Delayed Flight, Top Reason for Delay

#### Page 2: Flight Delay Analysis
- Column Chart - Main Reason for Delay
- Bar Chart - Cancelled Flights by Day Name
- Line Chart - Cancelled Flights Trend Over Time (Year & Month)
- Pie Chart - Cancellations by Reason Code
- Treemap - Cancellations by Airline

#### Page 3: Airline Performance Analysis
- Bar Chart - Top 10 Departure Airports
- Bar Chart - Top 10 Arrival Airports
- Column Chart - Average Arrival vs Departure Delay by Origin City

Slicers Used (Synced across all pages): Airline, Month, Year

### 5. Overall Analysis

1. Cancellations are low but concentrated: Overall cancellation rate is only 3%, but most cancellations are from a few airlines, mainly Southwest Airlines Co.
2. Late Aircraft Delay is the main reason for delay: Most delay minutes are caused by Late Aircraft Delay, followed by Carrier Delay and Weather Delay. For cancellations, Carrier is the main reason, followed by Weather and NAS.
3. Delays are a bigger problem than cancellations: 182 out of 999 flights were delayed by more than 15 minutes.
4. Day-wise pattern: Cancellations vary by Day Name, with certain weekdays showing higher cancellations.
5. Trend over time: Cancelled flights show ups and downs by Year and Month, with peaks in specific months due to weather and holiday traffic.
6. Airport performance: Top airports handle the most flights but also show higher average departure delay compared to arrival delay, meaning delays start at origin.
7. Arrival vs Departure Delay: Average departure delay is higher, which directly impacts arrival delay at destination cities.

Conclusion: Delays are driven mainly by Late Aircraft Delay and departure delays, while cancellations are mainly carrier and weather related. One late flight causes the next flight to be late, so improving aircraft turnaround time and focusing on top airlines / airports can significantly improve overall performance.

### 6. References

- Dataset: Downloaded from Kaggle - US Flight Delay and Cancellation Dataset
- AI Assistance: ChatGPT used for Learning Data Set, DAX 
- Tool: Microsoft Power BI
