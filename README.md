# Customer Service Complaint Analysis

## Project Overview

This project explores New York City 311 service request data to understand complaint patterns, geographical distribution, and complaint resolution time.

The analysis uses Python for data cleaning, exploratory data analysis, data visualization, and statistical testing to identify trends in public service complaints.

## Dataset

- **Dataset:** NYC 311 Service Requests
- **Original dimensions:** 364,558 rows and 53 columns
- **Key columns:** Created Date, Closed Date, Complaint Type, City, Latitude, Longitude
- **Source:** NYC 311 Service Requests dataset

The original dataset is not included in this repository.

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- SciPy
- Jupyter Notebook

## Analysis Performed

### 1. Data Understanding and Cleaning

- Inspected dataset dimensions, columns, and missing values.
- Identified missing values across the dataset.
- Removed records with missing Closed Date values.
- Removed records where Closed Date was earlier than Created Date.
- Replaced missing City values with "Unknown City".
- Converted Created Date and Closed Date into datetime format.

After filtering, 294,769 records remained for the resolution-time analysis.

**Note:** Records without a Closed Date were excluded. Consequently, unresolved complaints are not represented in the resolution-time calculations.

### 2. Complaint Frequency Analysis

- Analyzed the frequency of different complaint types.
- Identified the ten most frequently reported complaint categories.
- Compared complaint types within New York City.

The most frequent categories included Blocked Driveway, Illegal Parking, Noise - Street/Sidewalk, and Noise - Commercial.

### 3. Geographical Analysis

- Examined complaint distribution across cities.
- Created city-wise complaint frequency visualizations.
- Used scatter plots and hexbin plots to explore complaint concentration in Brooklyn.
- Used stacked bar charts to compare complaint categories across cities.

### 4. Resolution-Time Analysis

Calculated resolution time using:

`Resolution Time = Closed Date - Created Date`

Converted the resulting time difference into seconds for numerical analysis.

Descriptive statistics for the filtered records:

| Metric | Resolution Time |
|---|---:|
| Mean | 14,661.77 seconds |
| Median | 8,409 seconds |
| Minimum | 61 seconds |
| Maximum | 2,134,342 seconds |

The analysis also compared average resolution time across complaint types and city-complaint combinations.

**Important:** Resolution time measures the time between complaint creation and closure. It does not represent the time taken for the first response.

### 5. Statistical Analysis

Applied the Kruskal–Wallis H test to examine whether resolution-time distributions differed across complaint types.

**Test results:**
- H-statistic: 7,655.37
- Reported p-value: 0.0 (below the numerical precision displayed by the output)

The result indicates a statistically significant difference in resolution-time distributions among complaint types.

The test does not identify which specific complaint categories differ. Further post-hoc testing would be required for that comparison.

## Key Observations

- Blocked Driveway and Illegal Parking were the most frequently reported complaint categories.
- Complaint frequency varied across cities.
- Brooklyn's geographical visualizations showed areas with higher complaint concentrations.
- Resolution times varied across complaint categories.
- The Kruskal–Wallis test provided statistical evidence that resolution-time distributions were not identical across complaint types.

## Visualizations

The project includes:

- Missing values frequency plot
- Complaints per city bar chart
- Brooklyn complaint concentration scatter plot
- Brooklyn complaint concentration hexbin plot
- Complaint type frequency chart
- New York City complaint type chart
- City-wise stacked complaint chart
- Average resolution time by complaint type chart

## Limitations

- The original dataset and analysis source code are not included in the repository.
- Unresolved complaints were excluded from resolution-time analysis.
- Resolution time should not be interpreted as first-response time.
- The Kruskal–Wallis test does not identify which specific complaint categories differ.
- The analysis identifies patterns and statistical associations, not causal relationships.
- Complaint counts do not account for differences in city population or service-request exposure.

## Author

Sanket Ainapure
