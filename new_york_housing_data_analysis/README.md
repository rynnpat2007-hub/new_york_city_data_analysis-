
# New York City Housing Analysis, Short term Rentals vs Long Term Apartments

## Project Overview
This Project compares long term rental prices stored on Zillow to short term rentals listed on Airbnb. The goal of the project was to determine how the growth in Airbnb listings over time impacts rent prices in New York City, alongside comparing prices for average Airbnb listings to the average monthly rent within a ZIP code


## Technology Used

* Jupyter: Used to house the project
* Python : The coding language used to create the project
* Pandas: Used to:

    1.) Load data into the Jupyter Notebook 
 
    2.) First parse through data and identify key metrics, alongside areas in need of cleaning
 
    3.) Clean and reformat data 

* Geopandas: Assists with visualizations and creating the ZIP code column in the Airbnb dataset
* Seaborn and Matplotlib: Create graphs and visualizations
* DuckDB(SQL): Prepares data for graphs, utilizing queries to create the dataframes used in Seaborn/Matplotlib
## Data Cleaning Steps

Standardized column names to be uniformly lowercase and separated by underscores.

Filled missing Airbnb price rows with the median price for the neighbourhood, alongside filling remaining empty rows with the overall median price. This is done to ensure graphs can be made out of the price column

Set date columns to datetime and set 'zip_codes' columns to integers, making for easier graphing and visualizations.

Dropped any rows where the 'zip_codes' columns were empty, as merges would risk breaking if empty rows were maintained.

Filtered the Zillow dataset to only have rows where zillow zip_codes matched zip_codes within the Airbnb dataset, which made for a direct comparison between datasets.
## Methodology

Listing Availability: Airbnb Data is limited to when a listing is available for over 250 days, as this will allow for short term listings to be directly compared to longer term Zillow rent prices.

Limited Dates: Most graphs only analyze data from 2026 for a contemporary look at the market, though graph 3 specifically looks at data ranging from 2022 to 2026 as it measures metrics over time.

Apartment Types: Only full apartment type listings are included for visualizations, as they allow for a stronger comparison with rent for apartments.

Graph Scale: Graphs 2 and 3 feature a more concise look at a smaller number of ZIP codes so they limit data to the top 15 and 5 most active ZIP codes on Airbnb respectively. Graphs 1 and 4 feature a larger scale look at all of New York City, so all ZIP codes are included.
## Visualizations and Findings:
Graph 1:<img src="images/graph_1.png" width="800" alt="Graph 1">

Observations: 
* Average rent increases alongside commercial Airbnb listings
* There is notable variation in average rent for the areas with the lowest amount of Airbnbs. This could be emblematic of areas already occupied with high end luxury apartments not having any room for Airbnb operators.
* Most zip codes have between 0-200 Airbnb listings, with it being rare for listings to be above 200.


Graph 2: ![Graph 2](./images/graph_2)


Observations:
* Airbnb valuations dominate over rent valuations. This could be caused by multiple factors, including the fact airbnb listings are often done by those with less property than landlords of full apartments, and Airbnb housing  including being fully furnished
* The zip codes with higher Airbnb prices also featured higher rent prices, suggesting the two metrics move together
* The difference between Airbnb prices and rent prices decreases as Zip codes become less populated with listings. This could be explained by the fact prices for both Airbnb and apartment rents, naturally decreases in less desired neighbourhoods (this is not to contradict my analysis for graph 1 that certain luxury Zip codes have less Airbnb offerings, this trend refers to areas where both Airbnb and rent prices diminish)


Graph 3: ![Graph 3](./images/graph_3)


Observations:
* All graphs show the Airbnb Count has a massive spike in 2026. ZIP Code 10024 saw a second spike in June of 2026, though this is not visible in any other graphs 
* Median Rent goes through greater short-term peaks and troughs, but long term grows at a stable rate for all 5 graphs, though a slight jump is seen the first half of 2025
* An explanation for the jump in Airbnb listings is Local Law 18, which prohibits apartments from being rented on airbnb for less then 30 days (unless the seller lives with the renter, among other provisions). The law went into effect September 2023, so there could be a lagged result from hosts beginning to set longer term listings to avoid the provisions of the law.
* While the trends increase congruently, they do so at different rates. Even though the metrics are related, number of listings is more susceptible to change than rent prices.

Graph 4:![Graph 4](./images/graph_4.)

Observations:
* Airbnb listings consistently outpace rent prices. As hypothesized in Graph 2, this is likely caused by the fact Airbnb housing is often fully furnished and one of few properties owned by the seller, unlike a usual apartment which is empty and one of many properties owned by the landlord.
* There is a line of higher priced (relative to average rents) Airbnb listings in Manhattan and Brooklyn. This is emblematic of the two areas being particularly in demand areas to live, causing them to have the most expensive Airbnb listings.
## Data Sources and Acknowledgements
This Project is powered by publicly provided datasets:

Taken from insideairbnb.com
- Airbnb Data: [Inside Airbnb](https://insideairbnb.com/get-the-data/)

Taken from Zillow.com
- Zillow Data: [Zillow Research Data](https://www.zillow.com/research/data/)

Taken from opendata.cityofnewyork.us
- NYC ZIP Map Data: [NYC Open Data Portal](https://data.cityofnewyork.us/Health/Modified-Zip-Code-Tabulation-Areas-MODZCTA-Map/5fzm-kpwv)





## Project Directory
```
new_york_city_data_analysis/
├── data/
│   ├── processed/
│   │   ├── airbnb_clean
│   │   ├── zillow_clean
│   └── raw/
│   │   ├── 
│   │   ├── airbnb_listings
│   │   ├── 
│   │   └── zillow_rent_index
├── images/
│   ├── graph_1
│   ├── graph_2
│   ├── graph_3
│   └── graph_4
├── notebooks/
│   ├── Clean Notebook.ipynb
│   └── Workshopping Notebook.ipynb
├── README.md
└── requirements
```
## How to Run This Project Locally

Follow these steps to view and run the analysis on your machine:

1. **Download the Project:** Click the green **Code** button at the top right of this GitHub page, then click **Download ZIP**. Extract the folder on your computer.
2. **Launch Jupyter:** Open your terminal or command prompt, navigate to the unzipped folder, and launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
3. **Execute the Code:** 
   * Open and run `notebooks/Clean Notebook.ipynb` first to see the data cleaning pipeline.
   * Open `notebooks/Workshopping Notebook.ipynb` to view the initial drafts and visualization code.
