# NASA Meteorite Landings Analysis

This repository contains an exploratory data analysis of the [NASA Meteorite Landings dataset](https://data.nasa.gov/Space-Science/Meteorite-Landings/gh4g-9sfh).  
The goal is to understand the temporal and geographical distribution of meteorites, highlight historical patterns, and visualize interesting insights such as the noticeable peak in the 1930s.

## Dataset

The dataset, provided by NASA and originally compiled by the Meteoritical Society, includes more than **34,000 meteorite records** worldwide.  
Each record contains attributes such as:

- **Name** – meteorite identifier  
- **Year** – year of fall or discovery  
- **Mass** – mass in grams  
- **Coordinates** – latitude and longitude  
- **Fall/Found** – whether it was observed falling (*Fell*) or later discovered (*Found*)  
- **Class** – type/classification of meteorite  

---

## Features

- Data cleaning and preprocessing (handling invalid years, missing coordinates, etc.).  
- Temporal analysis (yearly and by decade).  
- Comparison between *Fell* and *Found* meteorites.  
- Visualizations:
  - Barplots of meteorites per year and decade.  
  - Maps showing global distribution.  
  - Mass distribution analysis.  

## Installation

Clone the repository and install the required Python packages:

```bash
git clone https://github.com/your-username/meteorite-analysis.git
cd meteorite-analysis
pip install -r requirements.txt

## License
This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

