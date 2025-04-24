# Lab 10 – Python and AI: Surrender your Data to our Future AI Helpers

**Andrew Meade** 
**Date Submitted:** [4/23/25]  

---

## Summary

The goal of this lab was to develop a Python-based tool, supported by large language model AI assistants(LLMs), for visualizing water quality data from the USGS. The lab involved three main parts: identifying water quality monitoring stations, analyzing trends in contamination levels, and creating a Streamlit web application to allow users to explore this data interactively. Using libraries like `pandas`, `matplotlib`, and `streamlit`, we created Python functions that filtered, visualized, and mapped water quality measurements.

Ultimately, we created a working Streamlit app that allows users to upload water quality datasets, choose contaminants to look at, filter by value, and view the results on an interactive map and chart. This report outlines the process, code, AI prompts used, and the lessons learned from building data tools with AI support.

---

## Tests & Results


The primary goal of the coding in the first two sections was to read and clean two CSV datasets from the USGS: one with monitoring station information and another with water quality measurements. We were given two files with data on testing stations and water contaminants, respectively. Our code was meant to display the stations on an interactive map and generate graphs showing data for all the different contaminants. 
In the third part, we developed a streamlit app using github to combine both of these functions in one interface that was more user-friendly.

### AI Models Used

- DeepSeek-V3(DeepSeek Chat, 2025 version)

###Prompt Log:

# AI-Assisted Development: Prompt History

## Part 1: Station Data Mapping

Goal: Giving the AI our assignment, from the lab report.

Prompt: "This is a section of a coding assignment: In this section, you will use the pandas Python library to access a .csv file downloaded from USGS.
1. Understand the station database downloaded from USGS.
a. Download the file named station.csv from the Canvas assignment.
b. Open the file using Excel or Google Sheets to examine its contents.
c. Take note of the headers and the types of information available in the database.
d. If you are using a cloud service, you must upload the files to the cloud environment.
2. Use your preferred LLM AI to generate a Python function that accesses the database, filters
for the names of water quality measurement sites, and displays the location information for
all sites without repetition.
3. Use your preferred LLM AI to create a map that pinpoints the location of every station in the
database"


Goal: Giving name of file specifically

Prompt: "csv file is stations.csv please rewrite"


Goal: Got an error running folium on anaconda, even after supposedly installing it.

Prompt: "can you do it without folium?"


Goal: Wass getting the code in sections, wanted something easier to deal with.

Prompt: "do it all in one code block I can copy please. I have the stations csv file uploaded and pandas library installed. PLease give me something I can paste directly into the notebook on Anaconda cloud and have it create this map for me with stations.csv file data"


Goal: Couldn't get it to pull any data from the file, so I gave the excel sheet directly to the AI.

Prompt: "this is the file. please adjust your code to work with these locations"


Goal: Was getting warning messages.

Prompt: "do you know what these warnings are? "


The AI said the warnings would disappear in subsequent runs, and they did, leaving me with a functional code block.
```Python
# Import required libraries
import pandas as pd
import matplotlib.pyplot as plt
import cartopy.crs as ccrs
import cartopy.feature as cfeature

# Function to load and display station information
def analyze_and_map_stations():
    # 1. Load the data
    try:
        df = pd.read_csv('station.csv')
        print("✅ station.csv loaded successfully")
        print(f"📊 Total monitoring locations: {len(df)}")
    except FileNotFoundError:
        print("❌ Error: station.csv not found in current directory")
        print("Please ensure the file is uploaded to your notebook environment")
        return
    
    # 2. Display basic info
    print("\nℹ️ Data Summary:")
    print(df.info())
    
    print("\n👀 First 5 locations:")
    display(df.head())
    
    # 3. Identify coordinate columns (using your file's specific column names)
    lat_col = 'LatitudeMeasure'
    lon_col = 'LongitudeMeasure'
    
    # 4. Create the map
    plt.figure(figsize=(14, 8))
    ax = plt.axes(projection=ccrs.PlateCarree())
    
    # Add map features
    ax.add_feature(cfeature.LAND, facecolor='lightgray')
    ax.add_feature(cfeature.OCEAN, facecolor='lightblue')
    ax.add_feature(cfeature.COASTLINE, edgecolor='black')
    ax.add_feature(cfeature.BORDERS, linestyle=':', edgecolor='gray')
    ax.add_feature(cfeature.LAKES, alpha=0.5, facecolor='lightblue')
    ax.add_feature(cfeature.RIVERS, edgecolor='lightblue')
    ax.add_feature(cfeature.STATES, linestyle=':', edgecolor='gray')
    
    # Plot monitoring locations with different colors by organization
    org_colors = {
        'USGS-KY': 'blue',
        '11NPSWRD_WQX': 'green',
        '31ORWUNT_WQX': 'red'
    }
    
    for org, color in org_colors.items():
        org_df = df[df['OrganizationIdentifier'] == org]
        if not org_df.empty:
            ax.scatter(org_df[lon_col], org_df[lat_col],
                       color=color, marker='o', s=50,
                       transform=ccrs.PlateCarree(),
                       alpha=0.7,
                       label=f'{org} Sites')
    
    # Set map extent with buffer (focusing on Kentucky region)
    buffer = 1.5  # degrees of buffer around stations
    ax.set_extent([
        df[lon_col].min() - buffer,
        df[lon_col].max() + buffer,
        df[lat_col].min() - buffer,
        df[lat_col].max() + buffer
    ])
    
    # Add title and legend
    plt.title('Water Quality Monitoring Stations in Kentucky Region', 
             fontsize=16, pad=20)
    plt.legend(loc='upper right')
    
    # Add gridlines
    gl = ax.gridlines(draw_labels=True, linestyle='--', alpha=0.5)
    gl.top_labels = False
    gl.right_labels = False
    
    # Save and show
    plt.savefig('water_quality_stations_map.png', dpi=300, bbox_inches='tight')
    print("\n🗺️ Station map created successfully!")
    print("💾 Saved as 'water_quality_stations_map.png' in your current directory")
    plt.show()

    # Return the dataframe for further analysis if needed
    return df

# Run the analysis and mapping
station_data = analyze_and_map_stations()

# Optional: Display additional information about the stations
if station_data is not None:
    print("\n🔍 Monitoring Location Types:")
    print(station_data['MonitoringLocationTypeName'].value_counts())
    
    print("\n🏛️ Organizations:")
    print(station_data['OrganizationIdentifier'].value_counts())
```
Figure 1: Code for Part 1

## Part 2: Water Quality Analysis

Goal: Giving the AI instructions from lab report again.

Prompt: "here is a second file, and instructions for part 2( pick whichever two characterisitics would be easiest): Part 2 - What's normal
In this section, you will access a different database containing information on the results of
various water quality tests. The goal is to work with a large dataset and extract specific, relevant
information.
1. Understand the results database downloaded from USGS.
a. Download the file named narrowresult.csv from the Canvas assignment.
b. Open the file using Excel or Google Sheets to examine its contents.
c. Take note of the headers and the types of information available in the database.
d. If you are using a cloud service, upload the file to your cloud environment.
2. Use your preferred LLM AI to generate a Python function that accesses the database, filters
for a desired water quality characteristic, and plots the results. Each site should be
represented as a separate line with a different color, where the Y-axis represents the
measured values and the X-axis represents time.
3. Ask the LLM AI to modify the code such that you can ask for two characteristics at the same
time."


Goal: Relaying an error message( did not copy the whole thing), fixing other issues.

Prompt: "Error message"
 "also the plot I got did not have labelled axes and the values were plotted in a way that didnt make any sense"

After that, I was able to get the code to work.
```Python
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.dates as mdates
from datetime import datetime

def plot_water_quality_characteristics(file_path, char1, char2):
    # Read and preprocess data
    df = pd.read_csv(file_path)
    
    # Convert and clean data
    df['ActivityStartDate'] = pd.to_datetime(df['ActivityStartDate'])
    df['ResultMeasureValue'] = pd.to_numeric(df['ResultMeasureValue'], errors='coerce')
    df = df.dropna(subset=['ResultMeasureValue', 'ActivityStartDate'])
    
    # Filter data for each characteristic
    df_char1 = df[df['CharacteristicName'].str.contains(char1, case=False, na=False)]
    df_char2 = df[df['CharacteristicName'].str.contains(char2, case=False, na=False)]
    
    # Create figure with proper layout
    plt.figure(figsize=(14, 10))
    
    # Plot first characteristic
    plt.subplot(2, 1, 1)
    if not df_char1.empty:
        for location, group in df_char1.groupby('MonitoringLocationIdentifier'):
            plt.plot(group['ActivityStartDate'], group['ResultMeasureValue'], 
                    marker='o', linestyle='-', label=str(location))
        
        plt.title(f'{char1} Measurements Over Time', fontsize=14, pad=20)
        plt.ylabel(f'{char1} ({df_char1["ResultMeasure/MeasureUnitCode"].iloc[0]})', fontsize=12)
        plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left', fontsize=10)
        plt.grid(True, alpha=0.3)
        
        # Format x-axis
        plt.gca().xaxis.set_major_formatter(mdates.DateFormatter('%Y-%m-%d'))
        plt.gca().xaxis.set_major_locator(mdates.AutoDateLocator())
        plt.xticks(rotation=45)
    else:
        plt.title(f'No {char1} Data Available', fontsize=14)
    
    # Plot second characteristic
    plt.subplot(2, 1, 2)
    if not df_char2.empty:
        for location, group in df_char2.groupby('MonitoringLocationIdentifier'):
            plt.plot(group['ActivityStartDate'], group['ResultMeasureValue'], 
                    marker='s', linestyle='--', label=str(location))
        
        plt.title(f'{char2} Measurements Over Time', fontsize=14, pad=20)
        plt.ylabel(f'{char2} ({df_char2["ResultMeasure/MeasureUnitCode"].iloc[0]})', fontsize=12)
        plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left', fontsize=10)
        plt.grid(True, alpha=0.3)
        
        # Format x-axis
        plt.gca().xaxis.set_major_formatter(mdates.DateFormatter('%Y-%m-%d'))
        plt.gca().xaxis.set_major_locator(mdates.AutoDateLocator())
        plt.xticks(rotation=45)
    else:
        plt.title(f'No {char2} Data Available', fontsize=14)
    
    plt.tight_layout()
    plt.show()
# Example usage
file_path = 'narrowresult.csv'
plot_water_quality_characteristics(file_path, 'Aluminum', 'Ammonia')
```
Figure 2: Code for Part 2

## Part 3: Streamlit App Development

Goal: Copied lab instructions(not included here to save space)

Prompt: "Copied lab instructions"


Goal: Gave the AI the smaller excel file, and since the larger one was too much for it to read, I copied many lines of the data it needed to work with as examples.

Prompt: "this code is made to run with the stations.csv file I gave you and a results file that contains many rows of this:"


Goal: First code had several libraries and initializations I didn't want to deal with or learn about.

Prompt: "I need you to try and rewrite it without unnecessary libraries and things that make it harder to run on streamlit"


Goal: Copied an Error message

Prompt: "Error message"


Goal: Copied another error message

Prompt: "Error message"


Goal: Gave it the code from part 2 for inspiration.

Prompt: "okay that worked for results for one of the sheets. I need it to take two file uploads, one of them being narrow results giving the graph you gave me, and also a map for the stations. csv file. This is example code of a python program that will make a map with that file so you can see what I'm talking about: (code from part 2)"


Goal: App was only taking one of the files at a time.

Prompt: "I want to be able to upload both files AT THE SAME TIME and get the outputs. I also want to be able to chose what characteristics to look for from the file"


Goal: thought I might have an error with the file I had made initializing libraries for the app.

Prompt: "can you also give me the requirements file to pull any libraries I need?"


Goal: Having interface issues, got an error message about bash.

Prompt: "still cannot upload two files at the same time, or get any map for the stations.csv file. What does bash mean?"


Goal: Copied lab instructions again to jog its memory.

Prompt: "I need the app to do all of this: n this section your goal is to develop a Streamlit app that allows the user to upload both
databases used in Part 1 and 2, to search for a contaminant in the databases. Once a
contaminant has been selected you should be able to define the range of values and dates that
you want to show. After modifying the ranges, update the map showing the location of the
stations with the contaminant within that range and measured during the time frame. It should
also show you a trend over time of the contaminant in all the stations shown. The graphing of the characteristics in your app is all wrong. I need to graph multiple characterstics and have legible trendlines and labelled axes"


Goal: Map was not working and was instead just blurry dots on a white box.

Prompt: "the map is not working Its just blurry dots on a white box"


Goal: Map was still gone. There had been a map earlier.

Prompt: "theres still no map under the dots on the spatial analysis. please return the map you had in earlier versions"


Goal: List of ongoing grievances.

Prompt: "1. The characteristic list needs to be in alphabetical order. 2. The trend lines need to be trend lines that go in one direction over time. The trend lines are starting at later points and going backwards to earlier dates, creating a zig-zag trendline. 3. The dots only map for certain characteristics. I want a base map with the dots showing concentration for characteristics like in earlier versions"

After that, I got the app to work. Below is the code for it, which is also contained in this Github Repository with all the files needed for the app. Also included is the URL to go to the streamlit app directly.
```Python
import streamlit as st
import pandas as pd
import plotly.express as px
from datetime import datetime

# Set page config
st.set_page_config(page_title="Water Quality Analyzer", layout="wide")

# App title
st.title("🌊 Water Quality Dashboard")

# File upload section
with st.sidebar:
    st.header("Upload Data")
    uploaded_files = st.file_uploader(
        "Upload both Results and Stations CSV files",
        type=["csv"],
        accept_multiple_files=True
    )

# Process uploaded files
results_df, stations_df = None, None
if uploaded_files and len(uploaded_files) == 2:
    for file in uploaded_files:
        try:
            df = pd.read_csv(file)
            if 'CharacteristicName' in df.columns:
                results_df = df
            elif 'MonitoringLocationIdentifier' in df.columns:
                stations_df = df
        except Exception as e:
            st.error(f"Error reading {file.name}: {str(e)}")

# Main analysis section
if results_df is not None and stations_df is not None:
    # Data processing
    results_df['ActivityStartDate'] = pd.to_datetime(results_df['ActivityStartDate'])
    results_df['ResultMeasureValue'] = pd.to_numeric(results_df['ResultMeasureValue'], errors='coerce')
    
    # Get unique characteristics in alphabetical order (FIX #1)
    characteristics = sorted(results_df['CharacteristicName'].unique())
    
    # Sidebar controls
    with st.sidebar:
        st.header("Analysis Parameters")
        selected_characteristics = st.multiselect(
            "Select Characteristics",
            characteristics,
            default=characteristics[:1] if len(characteristics) > 0 else []
        )
        
        # Date range selector
        min_date = results_df['ActivityStartDate'].min().to_pydatetime().date()
        max_date = results_df['ActivityStartDate'].max().to_pydatetime().date()
        date_range = st.date_input(
            "Select Date Range",
            value=(min_date, max_date),
            min_value=min_date,
            max_value=max_date
        )
        
        # Value range slider
        if selected_characteristics:
            char_data = results_df[results_df['CharacteristicName'].isin(selected_characteristics)]
            min_val = float(char_data['ResultMeasureValue'].min())
            max_val = float(char_data['ResultMeasureValue'].max())
            value_range = st.slider(
                "Select Value Range",
                min_value=min_val,
                max_value=max_val,
                value=(min_val, max_val)
            )

    # Filter data based on selections
    if selected_characteristics and len(date_range) == 2:
        filtered_results = results_df[
            (results_df['CharacteristicName'].isin(selected_characteristics)) &
            (results_df['ResultMeasureValue'] >= value_range[0]) &
            (results_df['ResultMeasureValue'] <= value_range[1]) &
            (results_df['ActivityStartDate'].dt.date >= date_range[0]) &
            (results_df['ActivityStartDate'].dt.date <= date_range[1])
        ].sort_values('ActivityStartDate')  # Sort by date (FIX #2)
        
        # Merge with station data
        merged_data = pd.merge(
            filtered_results,
            stations_df,
            on='MonitoringLocationIdentifier',
            how='left'
        ).dropna(subset=['LatitudeMeasure', 'LongitudeMeasure'])
        
        # Create tabs
        tab1, tab2 = st.tabs(["📈 Time Series", "🗺️ Station Map"])

        with tab1:
            # Interactive time series plot with proper sorted dates (FIX #2)
            st.subheader("Contaminant Trends Over Time")
            if not filtered_results.empty:
                fig = px.line(
                    filtered_results.sort_values('ActivityStartDate'),  # Ensure chronological order
                    x='ActivityStartDate',
                    y='ResultMeasureValue',
                    color='MonitoringLocationIdentifier',
                    line_group='CharacteristicName',
                    facet_col='CharacteristicName',
                    labels={
                        'ActivityStartDate': 'Date',
                        'ResultMeasureValue': 'Concentration',
                        'MonitoringLocationIdentifier': 'Station ID'
                    },
                    height=500
                )
                fig.update_layout(
                    legend_title_text='Station ID',
                    hovermode="x unified"
                )
                st.plotly_chart(fig, use_container_width=True)
            else:
                st.warning("No data available for the selected filters")

        with tab2:
            # Enhanced map visualization (FIX #3)
            st.subheader("Station Measurement Concentrations")
            if not merged_data.empty:
                # Create proper scatter map with color-coded concentrations
                fig = px.scatter_mapbox(
                    merged_data,
                    lat='LatitudeMeasure',
                    lon='LongitudeMeasure',
                    color='ResultMeasureValue',
                    size='ResultMeasureValue',
                    hover_name='MonitoringLocationName',
                    hover_data={
                        'CharacteristicName': True,
                        'ResultMeasureValue': ":.2f",
                        'ActivityStartDate': "|%b %d, %Y",
                        'LatitudeMeasure': False,
                        'LongitudeMeasure': False
                    },
                    color_continuous_scale=px.colors.sequential.Viridis,
                    zoom=7,
                    height=600
                )
                
                # Set map style and layout
                fig.update_layout(
                    mapbox_style="open-street-map",
                    margin={"r":0,"t":0,"l":0,"b":0},
                    coloraxis_colorbar={
                        'title': 'Concentration',
                        'thickness': 20
                    }
                )
                
                st.plotly_chart(fig, use_container_width=True)
                
                # Show data table
                st.subheader("Measurement Data")
                st.dataframe(
                    merged_data[[
                        'MonitoringLocationName',
                        'CharacteristicName', 
                        'ResultMeasureValue',
                        'ActivityStartDate'
                    ]].sort_values('ActivityStartDate', ascending=False),
                    height=300
                )
            else:
                st.warning("No station location data available for mapping")
    else:
        st.warning("Please select both date range and at least one characteristic")
else:
    st.info("Please upload both Results and Stations CSV files to begin analysis")
```
Figure 3: Code for Part 3
---

#### App URL:

https://lab10part3.streamlit.app/#measurement-locations
---

## Discussion

This lab helped demonstrate how AI models can assist in generating data visualization tools using Python. The use of LLMs made it faster to generate code and explore different methods for data interaction, but it still required human judgment for debugging, refining logic, and formatting output correctly. Building the Streamlit app also emphasized the importance of understanding how to use a few basic libraries and functions to work with the data.

A key takeaway was how effective LLMs are at barreling through complex coding tasks—but also how important it is to clearly define goals in prompts and to understand when it's doing something totally wrong. Providing detailed, specific input made the AI’s output much more useful and required fewer corrections.

---

## Conclusion

This lab provided hands-on experience in combining AI-generated code with real-world data analysis and visualization. By using pandas and Streamlit, we built tools that helped transform huge amounts of data that were hard to digest into interactive, interpretable results. Through trial and error, adjusting prompts, and repeated testing, we learned how to use LLMs to assist the coding process and create programs we wouldn't be able to otherwise.

---


