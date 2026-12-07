# API Integration and Data Visualization – Weather Forecast Analysis

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/API-OpenWeatherMap-orange" />
  <img src="https://img.shields.io/badge/Visualization-Matplotlib-11557C" />
  <img src="https://img.shields.io/badge/Visualization-Seaborn-4C72B0" />
  <img src="https://img.shields.io/badge/HTTP-Requests-green" />
  <img src="https://img.shields.io/badge/Project-Data%20Visualization-blue" />
</p>

<p align="center">
  <strong>Project Domain:</strong> Python Programming, API Integration & Data Visualization
  <br/>
  <strong>Programming Language:</strong> Python
  <br/>
  <strong>Libraries:</strong> Requests, Matplotlib, Seaborn
  <br/>
  <strong>API:</strong> OpenWeatherMap Forecast API
  <br/>
  <strong>Data Retrieval:</strong> HTTP GET Request
  <br/>
  <strong>Data Format:</strong> JSON
  <br/>
  <strong>Data Processing:</strong> JSON Parsing and Data Extraction
  <br/>
  <strong>Visualization Techniques:</strong> Time-Series Line Plots, Subplots
  <br/>
  <strong>Metrics Visualized:</strong> Temperature, Humidity, Wind Speed
  <br/>
  <strong>Execution Environment:</strong> Python IDLE / Command Prompt
</p>

---

## 1. Project Overview

The **API Integration and Data Visualization** project is a Python-based application that retrieves weather forecast information from the OpenWeatherMap API and presents the collected data through visualizations.

The application sends an HTTP GET request to the OpenWeatherMap Forecast API for a specified city. It receives forecast information in JSON format, extracts relevant weather parameters, and creates graphical representations using Matplotlib and Seaborn.

The project visualizes three important weather parameters:

- Temperature
- Humidity
- Wind Speed

The main objective is to understand how external APIs can be integrated with Python applications and how retrieved data can be processed and transformed into meaningful visual insights.

## 2. Project Highlights

- Integration with the OpenWeatherMap Forecast API.
- Real-time API request execution when the application runs.
- Weather forecast data retrieval using Python Requests.
- HTTP response and error handling.
- JSON response processing.
- Extraction of temperature, humidity, wind speed, and forecast timestamps.
- Time-series visualization using Seaborn.
- Multiple charts arranged using Matplotlib subplots.
- Separate visualizations for three weather parameters.
- Custom chart titles, axis labels, markers, and formatting.
- Command-line execution using Python.

## 3. Project Objectives

- Understand API integration using Python.
- Retrieve weather forecast information from a public API.
- Learn how HTTP GET requests work.
- Understand JSON-based API responses.
- Extract meaningful information from nested JSON data.
- Process weather forecast records using Python.
- Visualize time-dependent weather information.
- Explore Matplotlib and Seaborn visualization libraries.
- Understand how data visualization helps communicate information clearly.

## 4. Features and Functionality

### 4.1 OpenWeatherMap API Integration

Connects to the OpenWeatherMap Forecast API to retrieve forecast information for the configured city.

### 4.2 City-Based Weather Retrieval

Uses a city configuration to specify the location for which forecast data should be requested.

The current script is configured for:

```python
CITY = "Delhi,IN"
```

The city can be changed in the source code.

### 4.3 Weather Forecast Data Retrieval

Sends an HTTP GET request to the forecast endpoint and retrieves the API response.

### 4.4 JSON Data Processing

Converts the API response into JSON data and checks whether the expected forecast records are available.

### 4.5 Temperature Visualization

Displays forecast temperature values over time using a line plot.

- X-axis: Forecast date and time
- Y-axis: Temperature in Celsius
- Visualization: Line plot with circular markers

### 4.6 Humidity Visualization

Displays forecast humidity values over time.

- X-axis: Forecast date and time
- Y-axis: Humidity percentage
- Visualization: Line plot with square markers

### 4.7 Wind Speed Visualization

Displays forecast wind speed values over time.

- X-axis: Forecast date and time
- Y-axis: Wind speed in meters per second
- Visualization: Line plot with diamond markers

### 4.8 Multiple Chart Layout

Combines all three visualizations into one figure using Matplotlib's subplot functionality.

### 4.9 Error Handling

Uses HTTP response validation and exception handling to manage request failures, missing data, and API errors.

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OpenWeatherMap API | Provides weather forecast information |
| Requests | Sends HTTP GET requests and retrieves API responses |
| Matplotlib | Creates figures, axes, and subplot layouts |
| Seaborn | Creates weather data line plots |
| JSON | Represents the API response data |
| Python IDLE | Development and execution environment |
| Command Prompt | Used to install libraries and execute the script |

## 6. Programming Language and Libraries

### Python

Python is used to implement the complete workflow, including API communication, response processing, data extraction, visualization, and error handling.

### Requests

The Requests library is used to communicate with the OpenWeatherMap API.

The project uses:

- `requests.get()` to send an HTTP GET request.
- `params` to pass API parameters.
- `response.raise_for_status()` to check HTTP errors.
- `response.json()` to convert the response into JSON data.

### Matplotlib

Matplotlib is used to create the visualization figure and organize multiple charts.

The project uses:

- `plt.figure()` to create the visualization figure.
- `plt.subplot()` to arrange multiple charts.
- `plt.xticks()` to rotate date labels.
- `plt.title()` to set chart titles.
- `plt.ylabel()` to label the vertical axis.
- `plt.tight_layout()` to improve chart spacing.
- `plt.show()` to display the final visualization.

### Seaborn

Seaborn is used to generate the three weather-related line plots.

The project uses:

- `sns.lineplot()` for temperature visualization.
- `sns.lineplot()` for humidity visualization.
- `sns.lineplot()` for wind speed visualization.

## 7. API Integration Details

### OpenWeatherMap Forecast API

The application uses the OpenWeatherMap 5-day weather forecast endpoint.

**API Endpoint:**

```text
https://api.openweathermap.org/data/2.5/forecast
```

**HTTP Method:** GET

### API Request Parameters

| Parameter | Description |
|---|---|
| `q` | Specifies the city name |
| `appid` | Provides the OpenWeatherMap API key |
| `units` | Specifies the measurement system |

The project uses:

```python
params = {
    "q": city,
    "appid": API_KEY,
    "units": "metric"
}
```

The metric unit system provides temperature in Celsius and wind speed in meters per second.

### API Response

The API returns forecast information in JSON format.

The application checks for the `list` field, which contains the forecast entries.

The following fields are extracted from each forecast entry:

| JSON Field | Extracted Information |
|---|---|
| `dt_txt` | Forecast date and time |
| `main.temp` | Temperature |
| `main.humidity` | Humidity |
| `wind.speed` | Wind speed |

## 8. Data Processing Techniques

### 8.1 API Response Validation

Checks whether the API request completed successfully before processing the returned data.

### 8.2 JSON Parsing

Uses `response.json()` to convert the API response into a Python data structure.

### 8.3 Data Extraction

Extracts the required weather parameters from the nested JSON response.

### 8.4 Iterative Data Processing

Uses a `for` loop to iterate through forecast entries and collect the required values.

### 8.5 List-Based Data Storage

Stores forecast timestamps, temperatures, humidity, and wind speed in separate Python lists.

### 8.6 Error Handling

Uses exception handling to manage request-related errors and avoid processing unavailable data.

## 9. Data Visualization Techniques

### 9.1 Time-Series Line Plot

A line plot is used to represent how weather parameters change across forecast timestamps.

### 9.2 Multiple Subplots

Uses a three-row, one-column layout to display temperature, humidity, and wind speed separately.

### 9.3 Chart Formatting

Uses titles, axis labels, rotated timestamps, and different marker styles to make the charts easier to interpret.

### Visualization Summary

| Chart | X-Axis | Y-Axis | Chart Type |
|---|---|---|---|
| Temperature | Forecast date/time | Temperature (°C) | Line plot |
| Humidity | Forecast date/time | Humidity (%) | Line plot |
| Wind Speed | Forecast date/time | Wind Speed (m/s) | Line plot |

## 10. Methods and Functions Used

| Method / Function | Description |
|---|---|
| `requests.get()` | Sends an HTTP GET request |
| `response.raise_for_status()` | Raises an exception for unsuccessful HTTP responses |
| `response.json()` | Converts the API response into JSON data |
| `response.status_code` | Can be used to inspect the HTTP status code |
| `sns.lineplot()` | Creates line plots |
| `plt.figure()` | Creates a Matplotlib figure |
| `plt.subplot()` | Arranges multiple plots |
| `plt.xticks()` | Configures X-axis tick labels |
| `plt.title()` | Adds chart titles |
| `plt.ylabel()` | Adds Y-axis labels |
| `plt.tight_layout()` | Adjusts subplot spacing |
| `plt.show()` | Displays the visualization |
| `print()` | Displays status and error messages |
| `input()` | Waits for user input before the program exits |

### Custom Functions

**`fetch_weather_data(city)`**

- Accepts the city name as an argument.
- Prepares the API request parameters.
- Sends a GET request to the OpenWeatherMap endpoint.
- Checks the HTTP response.
- Converts the response into JSON.
- Validates the presence of forecast data.
- Returns the retrieved data or `None` when the request fails.

**`extract_weather_info(data)`**

- Accepts the API response data.
- Checks whether data is available.
- Initializes lists for dates, temperatures, humidity, and wind speed.
- Iterates through the forecast records.
- Extracts the required weather values.
- Returns the four lists for visualization.

**`plot_weather(dates, temperatures, humidity, wind_speeds)`**

- Accepts the extracted weather information.
- Checks whether forecast timestamps are available.
- Creates a Matplotlib figure.
- Generates three Seaborn line plots.
- Adds chart titles and axis labels.
- Rotates forecast timestamps.
- Adjusts subplot spacing.
- Displays the final visualization.

## 11. Implementation Workflow

1. Import the required Python libraries.
2. Configure the OpenWeatherMap API key.
3. Specify the city name.
4. Define the forecast API endpoint.
5. Create the `fetch_weather_data()` function.
6. Prepare the API request parameters.
7. Send an HTTP GET request.
8. Validate the API response.
9. Convert the response into JSON.
10. Extract forecast information using `extract_weather_info()`.
11. Store timestamps, temperature, humidity, and wind speed in separate lists.
12. Pass the extracted information to `plot_weather()`.
13. Create three separate line plots using Seaborn.
14. Arrange the charts using Matplotlib subplots.
15. Display the final weather visualization.

### Workflow Diagram

```text
             Start Application
                    |
                    v
           Import Python Libraries
                    |
                    v
         Configure API Key and City
                    |
                    v
        Define OpenWeatherMap Endpoint
                    |
                    v
          Send HTTP GET Request
                    |
                    v
          Receive API Response
                    |
                    v
          Validate HTTP Response
                    |
                    v
           Convert Response to JSON
                    |
                    v
         Extract Forecast Information
                    |
                    v
        Store Data in Separate Lists
                    |
                    v
          Create Weather Visualizations
                    |
          +---------+---------+
          |         |         |
          v         v         v
      Temperature Humidity Wind Speed
       Line Plot  Line Plot  Line Plot
          |         |         |
          +---------+---------+
                    |
                    v
          Arrange Using Subplots
                    |
                    v
          Display Final Visualization
                    |
                    v
                 End
```

## 12. Project Architecture and Structure

```text
API-INTEGRATION-AND-DATA-VISUALIZATION/
│
├── API_INTEGRATION_AND_DATA_VISUALIZATION.py
│
└── README.md
```

### File Description

| File | Description |
|---|---|
| `API_INTEGRATION_AND_DATA_VISUALIZATION.py` | Main Python script for API integration, weather data extraction, and visualization |
| `README.md` | Project documentation |

## 13. Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/API-INTEGRATION-AND-DATA-VISUALIZATION.git
```

### Step 2: Navigate to the Project Directory

```bash
cd API-INTEGRATION-AND-DATA-VISUALIZATION
```

### Step 3: Install Required Libraries

```bash
pip install requests matplotlib seaborn
```

### Step 4: Configure the API Key

Create an OpenWeatherMap API key and configure it securely in the Python application.

For safer configuration, use an environment variable instead of writing the key directly in the source code.

Example:

```python
import os

API_KEY = os.getenv("OPENWEATHERMAP_API_KEY")
```

On Windows Command Prompt, set the variable for the current terminal session:

```cmd
set OPENWEATHERMAP_API_KEY=your_api_key
```

### Step 5: Configure the City

```python
CITY = "Delhi,IN"
```

Change the city if you want to retrieve forecast information for another supported location.

### Step 6: Run the Application

```bash
python API_INTEGRATION_AND_DATA_VISUALIZATION.py
```

### Step 7: View the Visualization

After successful API retrieval and data extraction, the application displays three weather forecast charts:

- Temperature over time
- Humidity over time
- Wind speed over time

## 14. Expected Visualization Output

The application generates a single figure containing three vertically arranged line charts.

**Chart 1 – Temperature Over Time**

Displays forecast temperature changes in degrees Celsius.

**Chart 2 – Humidity Over Time**

Displays forecast humidity changes as percentages.

**Chart 3 – Wind Speed Over Time**

Displays forecast wind speed changes in meters per second.

*The actual plotted values depend on the API response received when the application runs.*

## 15. Current Implementation Limitations

- The city is configured directly in the Python script rather than entered dynamically by the user.
- The API key must be configured before execution.
- The application depends on internet connectivity and API availability.
- The script does not save the retrieved forecast data to a CSV or database.
- The visualizations are displayed but are not exported as image files.
- The application does not provide an interactive dashboard.
- No historical weather dataset is stored for long-term comparisons.
- The application does not implement automated API retry logic.
- The current implementation focuses on three weather parameters: temperature, humidity, and wind speed.

## 16. Future Enhancements

- Allow users to enter city names dynamically.
- Add interactive dashboards using Streamlit or Plotly.
- Save API data into CSV and Excel files.
- Store forecast information in a database.
- Add weather condition and precipitation visualizations.
- Include minimum and maximum temperature comparisons.
- Add date-based filtering.
- Implement API retry mechanisms and improved error reporting.
- Export charts as PNG or PDF files.
- Compare forecast information across multiple cities.
- Add historical weather data analysis where supported by the data source.
- Use environment variables for secure API key management.

## 17. Learning Outcomes

Through this project, I gained practical experience in:

- Python programming and function development.
- Working with public APIs.
- Sending HTTP GET requests using Requests.
- Understanding API request parameters and JSON responses.
- Extracting information from nested JSON structures.
- Handling HTTP and request-related errors.
- Processing forecast data using Python lists and loops.
- Creating time-series visualizations.
- Using Matplotlib for chart layouts and subplots.
- Using Seaborn for statistical data visualization.
- Understanding how API integration and data visualization work together.

## 18. Conclusion

The API Integration and Data Visualization project demonstrates how Python can be used to retrieve information from an external API and convert the returned data into meaningful visual representations.

By integrating the OpenWeatherMap Forecast API with Requests, Matplotlib, and Seaborn, the application retrieves forecast information and visualizes temperature, humidity, and wind speed over time.

This project strengthened my understanding of API communication, JSON data processing, Python libraries, and data visualization techniques while providing practical experience in building a data-driven application.

---

**GitHub Repository:** [API Integration and Data Visualization](https://github.com/Bhuvaneshwari244/API-INTEGRATION-AND-DATA-VISUALIZATION)



*COMPANY*: CODETECH IT SOLUTIONS

*NAME*: BHUVANESHWARI REBBA

*INTERN ID*: CT04WTP

*DOMAIN*: PYTHON PROGRAMMING

*DURATION*: 4 WEEKS

*MENTOR*: NEELA SANTHOSH

##I USED THE PYTHON TO FETCH DATA FROM A PUBLIC API (E.G., OPENWEATHERMAP) AND CREATE VISUALIZATIONS USING SEABORN. AND I DONE THIS TASK BY RUNNING THE IDLE PLATFORM AND COMMAND PROMPT TO EXECUTE OR INSTALL SOME LIBRARIES

*OUTPUT*:

![Image](https://github.com/user-attachments/assets/be047e99-83ac-4973-b279-cb1af1387531)
