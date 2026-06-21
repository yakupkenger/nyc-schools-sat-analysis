# nyc-schools-sat-analysis

# NYC Public Schools — SAT Performance Analysis

Analysis of New York City public high school SAT performance using pandas, exploring which schools and boroughs stand out in math, reading, and writing scores.

## Dataset

`data/schools.csv` — NYC public school SAT results, including school name, borough, and average scores for math, reading, and writing (each out of 800).

## Questions Answered

1. **Which schools have the best math results?** Schools scoring at least 80% of the maximum possible math score (640/800).
2. **What are the top 10 performing schools by combined SAT score?** Based on the sum of math, reading, and writing averages.
3. **Which borough has the largest variation in combined SAT scores?** Comparing standard deviation of total SAT scores across boroughs.

## Key Findings

- **Manhattan** has the highest standard deviation in combined SAT scores (~230), indicating the widest performance gap between its schools — despite having fewer schools (89) than Brooklyn (109) or the Bronx (98).
- [İstersen en iyi math okulu / top 1 okulun ismini de buraya ekleyebilirsin]

## Tools

- Python, pandas

## How to Run

1. Install dependencies: `pip install pandas`
2. Open `nyc_schools_analysis.ipynb` and run all cells