# NYC Citi Bike Trends

An interactive look at **who rides NYC Citi Bike, when they ride, and where trips start**—based on August 2019 trip data.

**[Open the interactive Tableau story →](https://public.tableau.com/app/profile/jonah.rahn/viz/NYCBIke/NYCCitiBike?publish=yes)**  
**[Open the local showcase page →](showcase.html)** (open in your browser after cloning)

## The problem

Bike-share operators need a clear picture of demand: peak hours, busy neighborhoods, and whether riders are members or one-time customers. Without that, it is hard to staff docks, plan bike placement, or market memberships effectively.

## What I did

1. Cleaned and prepared August 2019 Citi Bike trip data in Python (Jupyter / pandas), including converting trip length into a format Tableau can use.
2. Built an interactive Tableau Public story with maps, charts, and heatmaps to explore usage patterns.
3. Summarized the clearest trends for a business audience.

## Key findings

- **Most rides are by members.** Over 75% of trips came from subscribers (annual members), not casual one-time customers.
- **Riders peak around commute hours.** Heatmaps show the busiest times lining up with a typical 9-to-5 workday.
- **Male members make up the core user base.** When membership type and gender are viewed together, male subscribers account for the largest share of trips.
- **High-traffic start areas stand out on the map.** Certain neighborhoods generate far more trip starts than others.

## Visual walkthrough

### Where people ride, who they are, and when demand peaks

![Landing dashboard: map of busy start areas, member vs casual pie chart, and trips by hour](Images/Initial.png)

The first view combines a map of high-traffic start locations, a pie chart of members vs. casual riders, and a bar chart of trips throughout the day.

### How long trips tend to last

![Trip duration distribution](Images/duration.png)

This chart shows the spread of trip lengths across all users—not a single average number, but how common shorter vs. longer rides are.

### Trip length by reported gender

![Trip duration split by gender](Images/gender_duration.png)

The same duration view, split by the gender categories in the dataset (including unknown / not reported).

### Busy hours across the week

![Heatmap of trip starts by day and hour](Images/heatmap1.png)

Darker cells mean more trips. The darkest blocks cluster around weekday commute times.

### Busy hours by gender

![Heatmap of trip starts by day, hour, and gender](Images/heatmap2.png)

Same view with gender included, highlighting differences in when each group rides.

### Who uses the system most

![Usage by membership type and gender](Images/heatmap3.png)

Combining membership type and gender shows that male subscribers are the largest customer segment in this dataset.

## Tools used

- Python (Jupyter Notebook, pandas)
- Tableau Public

## Explore the repo

| File | What it is |
|------|------------|
| `showcase.html` | Plain-language walkthrough with key charts |
| `NYC_CitiBike_Challenge.ipynb` | Notebook that prepares the trip data for Tableau |
| `Images/` | Screenshots from the Tableau story |
| `requirements.txt` | Python packages for the notebook |

```bash
open showcase.html   # or double-click the file
```

The full interactive dashboard lives on Tableau Public (link at the top). Source CSVs are large and are not stored in this repository.
