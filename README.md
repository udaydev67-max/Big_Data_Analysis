# Big Data Analysis – District Crop Yield Analysis using MapReduce

My first Big Data Analysis project, developed as part of the BDA-025 MapReduce Lab. This project focuses on analysing agricultural crop production data across Indian districts using Hadoop-inspired MapReduce techniques.

The project processes crop production data to calculate district-wise crop yields, aggregate results, and identify districts with the least stable crop yields over multiple years.

### Key Features
- **Data Cleaning:** Filters invalid records and prepares crop production data for analysis.
- **MapReduce Processing:** Implements three jobs for cleaning, aggregation, and ranking.
- **Combiner:** Reduces intermediate data before sending it to reducers.
- **Custom Partitioner:** Distributes records across reducers based on state or region.
- **Crop Yield Analysis:** Calculates average yields for different districts, crops, and seasons.
- **Stability Analysis:** Identifies districts with the most inconsistent crop yields.
- **Data Visualization:** Displays crop yield comparisons and stability insights.
- **Combiner Experiment:** Compares MapReduce performance with the combiner enabled and disabled.

### Technologies & Concepts
- Big Data Analytics
- Hadoop MapReduce Concepts
- Python
- HTML, CSS & JavaScript
- Data Processing and Aggregation
- Data Visualization

### Dataset
Crop Production in India dataset containing:
- State Name
- District Name
- Crop Year
- Season
- Crop
- Area
- Production

### Project Objectives
The main objective is to understand how MapReduce works through a practical agricultural data analysis use case and explore how distributed data processing can help identify crop yield patterns and agricultural stability across Indian districts.

### Sustainable Development Goals
- **SDG 2 – Zero Hunger:** Supporting agricultural productivity analysis.
- **SDG 13 – Climate Action:** Exploring crop yield variations and stability.

This project represents my first step into Big Data Analytics, helping me gain practical experience with MapReduce workflows, data processing, aggregation, and analytical visualization.
