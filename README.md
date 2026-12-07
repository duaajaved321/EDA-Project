# Pakistan Real Estate Price Analysis | Exploratory Data Analysis

An exploratory data analysis project using property listings collected from **Zameen.com** to understand which factors are associated with property prices in Pakistan.

The analysis explores how **city, location, property size, property type, sale/rent purpose, and property features** relate to listed prices. It uses Python to clean the data, explore patterns, and communicate findings through visual analysis.

## Project Question

**What factors are associated with property prices in Pakistan?**

This project looks at the data from a buyer's, seller's, and real-estate analyst's perspective. It focuses on comparing properties fairly and understanding why prices can vary across locations and property types.

## Dataset

The notebook starts with **18,255 property listings and 37 selected columns** from the scraped dataset. The analysis focuses on fields such as:

| Category | Example fields |
|---|---|
| Location | City, Location |
| Property details | Type, Area, Bedrooms, Bathrooms |
| Listing details | Price, Purpose |
| Building details | Built in year, Floors, Kitchens |
| Property features | Electricity Backup, Lawn or Garden, and other listed amenities |

The repository includes the original scraped CSV and a refined dataset created during preparation.

## What I Did

1. **Loaded and explored the data** using Pandas to understand its structure and key columns.
2. **Selected relevant features** related to location, size, price, property type, and amenities.
3. **Prepared the data** by reviewing missing values and standardizing columns for analysis.
4. **Created a feature score** to explore whether property amenities could be summarized into a single measure.
5. **Explored price patterns** using descriptive statistics and visualizations.
6. **Compared property groups** by city, location, property type, and whether the listing was for sale or rent.

## Key Questions Explored

- How do listed prices differ across cities and localities?
- How does property area relate to price?
- Do houses, flats, and other property types show different price patterns?
- How do sale and rental listings compare?
- How are bedroom and bathroom counts related to listed prices?
- What can property amenities tell us about listing differences?

## Main Takeaways

The analysis points to several useful patterns:

- **Location matters:** Prices vary considerably between cities and localities.
- **Property size matters:** Larger covered areas are generally associated with higher asking prices.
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
2. Review the data preparation steps and visual analysis.
3. To run it in Google Colab, upload the original CSV file and update the file path in the notebook if needed.

## Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data cleaning and preparation
- Handling missing values
- Feature engineering
- Descriptive statistics
- Data visualization
- Comparing patterns across categories
- Communicating data insights

## Conclusion

This project uses real-estate listing data to explore the factors linked with asking prices in Pakistan. It demonstrates a practical EDA workflow: understanding a dataset, preparing it for analysis, exploring relationships, and turning the results into understandable insights.

---

**Repository:** [EDA Project – Pakistan Real Estate Analysis](https://github.com/duaajaved321/EDA-Project)
