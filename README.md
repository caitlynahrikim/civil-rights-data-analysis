# Mechanical Restraint in Harris County, TX Schools
 
An R analysis of who is mechanically restrained in Harris County public schools, using 2020-21 data from the U.S. Department of Education's Civil Rights Data Collection (CRDC).
 
<img width="798" height="401" alt="Zoomed in Map View" src="https://github.com/user-attachments/assets/fa4b36ed-23e5-4a2a-9447-a0d3dd3d4883" />

<img width="798" height="400" alt="Map of Harris County" src="https://github.com/user-attachments/assets/2bc4c991-a123-4947-9a78-5e314406591b" />

 
## Question
 
Do reported rates of mechanical restraint differ by race and gender, and how do they line up with the demographics of the neighborhoods around each school?
 
## What we found
 
- **Reported cases are rare.** The 734 schools with usable data reported 14 mechanically restrained students, at 9 schools.
- **Data gaps are a central finding.** 372 of the 1,106 Harris County schools in the CRDC file have no usable count for this metric. Of those, 347 are coded `-11`, which means the Department of Education suppressed the data over quality concerns. That includes all 276 Houston ISD schools in the file.
- **The counts are too small to establish a disparity.** They show where to look more closely, not a reliable difference between groups.
 
| Group | Students restrained | Enrolled at reporting schools |
|---|---|---|
| Hispanic or Latino male | 7 | 179,221 |
| Hispanic or Latino female | 3 | 172,380 |
| Black or African American female | 2 | 57,281 |
| Black or African American male | 1 | 59,740 |
| White female | 1 | 52,653 |
| White male | 0 | 56,386 |
 
No cases were reported for the other race and gender groups.
 
## How it works
 
`school_analysis.qmd` has two main functions:
 
- `create_plot(county)` charts restraint rates by race and gender for a county.
- `create_map(county, race)` builds an interactive Leaflet map. It layers school-level restraint rates over the share of each Census tract's population in the selected racial group.
 
**Tools:** R, Quarto, tidyverse, sf, leaflet, tidycensus, tigris
 
## My contribution
 
This was a three-person project with Lily Schroeder and Annabelle Daniels. I built the interactive map and the `create_map()` function, which joins school locations, CRDC counts, enrollment, and Census data.
 
## Run it
 
1. Clone the repo and open `MP3.Rproj` in RStudio.
2. Install the packages: `install.packages(c("tidyverse", "leaflet", "tidycensus", "viridis", "sf", "tigris", "htmltools"))`
3. Get a free [Census API key](https://api.census.gov/data/key_signup.html), then run `tidycensus::census_api_key("YOUR_KEY", install = TRUE)`.
4. Render `school_analysis.qmd`.
 
To see the finished report without running anything, download the repo and open `school_analysis.html`.
 
## Limitations
 
- The analysis covers mechanical restraint only, and excludes students served under IDEA (the federal special education law), who are counted in separate columns.
- The data covers 2020-21, when COVID-19 disrupted in-person school, so it may not reflect a typical year.
- Counts are self-reported by districts, so underreporting is possible.
- The data files used here report gender only as male or female, so nonbinary students are not represented.
- `create_map()` currently works only for Texas counties.
 
## Data sources
 
- [Civil Rights Data Collection](https://civilrightsdata.ed.gov/), 2020-21
- NCES Public School Locations, 2021-22
- 2020 Decennial Census, via tidycensus
 
## Credits
 
Created for SDS 192 at Smith College. Professor Lindsay Poirier provided the assignment, starter code, and helper functions.
