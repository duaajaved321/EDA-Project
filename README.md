# Pakistan Real Estate Price Analysis | Exploratory Data Analysis

An exploratory data analysis project using property listings collected from **Zameen.com** to understand which factors are associated with property prices in Pakistan.

The analysis explores how **city, location, property size, property type, sale/rent purpose, and property features** relate to listed prices. It uses Python to prepare the data, explore patterns, and communicate findings through visual analysis.

## Project Question

**What factors are associated with property prices in Pakistan?**

## Project Workflow

```mermaid
flowchart TD
    A["Zameen.com property listings"] --> B["Load data with Pandas"]
    B --> C["Select relevant property and location columns"]
    C --> D["Prepare data and review missing values"]
    D --> E["Create a Luxury Score feature from amenity columns"]
    E --> F["Explore prices, property sizes, locations and property types"]
    F --> G["Visualize patterns with Matplotlib and Seaborn"]
    G --> H["Summarize findings about property prices"]
```

## Dataset

The notebook starts with **18,255 property listings and 37 selected columns** from the scraped dataset. The analysis focuses on:

| Category | Example fields |
|---|---|
| Location | City, Location |
| Property details | Type, Area, Bedrooms, Bathrooms |
| Listing details | Price, Purpose |
| Building details | Built in year, Floors, Kitchens |
| Property features | Electricity Backup, Lawn or Garden, and other listed amenities |

The repository includes the original scraped CSV and a refined dataset created during preparation.

## What I Did

1. **Loaded and explored the data** using Pandas.
2. **Selected relevant columns** related to location, property size, price, property type, and amenities.
3. **Prepared the data** by reviewing missing values and standardizing fields for analysis.
4. **Engineered a Luxury Score feature** to combine multiple property amenities into one feature.
5. **Explored price patterns** using descriptive statistics and visualizations.
6. **Compared property groups** by city, location, property type, and whether the listing was for sale or rent.

## Feature Engineering: Luxury Score

One specific feature engineering step in this project was creating a **Luxury Score**.

Instead of examining every amenity separately, I selected **23 amenity-related columns**—including features such as double-glazed windows, central air conditioning, central heating, furnished status, study rooms, swimming pools, gyms, and nearby facilities.

The intended approach was to:
- Convert the presence of each amenity into a binary value (1 for present, 0 for absent).
- Add these values for each property.
- Store the total as a new `Luxury_Score` feature.

This creates one combined measure that can be explored alongside price, location, and property size.

**Important implementation note:** The saved notebook output currently shows the generated `Luxury_Score` as zero for every row. This means the amenity-value conversion needs to be checked against the actual values in the source columns before the score can be used for meaningful comparisons. The feature is included as an engineering attempt, not as a validated result.

## Key Questions Explored

- How do listed prices differ across cities and localities?
- How does property area relate to price?
- Do houses, flats, and other property types show different price patterns?
- How do sale and rental listings compare?
- How are bedroom and bathroom counts related to listed prices?
- How can property amenities be combined into a single feature for further analysis?

## Main Takeaways

The analysis explores several patterns:

- **Location matters:** Prices vary considerably between cities and localities.
- **Property size matters:** Larger properties are generally listed at higher prices.
- **Property features add context:** Bedrooms, bathrooms, and amenities help describe differences between listings.
- **High-priced listings affect averages:** A small number of expensive properties can make price distributions strongly skewed.

These are exploratory observations from listing data. They describe relationships in the dataset and should not be interpreted as proof that one feature causes a price change.

## Tools & Libraries

- **Python** — analysis
- **Pandas** — data loading, cleaning, and manipulation
- **NumPy** — numerical operations
- **Matplotlib** — data visualization
- **Seaborn** — statistical visualizations
- **Google Colab** — notebook environment

## Repository Structure

```text
EDA-Project/
├── EDA_Project (1).ipynb
├── Scraped_Zameen_Data.xlsx - Sheet1.csv
├── zameen_refined_data.csv
└── README.md
```

## How to Explore the Project

1. Open the [EDA notebook](EDA_Project%20(1).ipynb) in GitHub or Google Colab.
2. Review the data preparation, Luxury Score feature engineering, and visual analysis.
3. To run it in Google Colab, upload the original CSV file and update the file path in the notebook if needed.

## Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data cleaning and preparation
- Feature engineering
- Descriptive statistics
- Data visualization
- Comparing patterns across categories
- Communicating data insights

## Conclusion

This project uses real-estate listing data to explore factors associated with asking prices in Pakistan. It demonstrates a practical EDA workflow: understanding a dataset, preparing it for analysis, creating a derived feature, exploring relationships, and communicating insights.

---

**Repository:** [EDA Project – Pakistan Real Estate Analysis](https://github.com/duaajaved321/EDA-Project)
