# NYC Charter Schools Map

An interactive map and analysis of all 281 charter schools in New York City's five boroughs (2024–25 school year).

**Live map:** https://novexlabcode.github.io/nyc-charter-schools-map/index.html

## Key findings
- **15.1%** of NYC public school students attend a charter school (147,203 of 973,925).
- **24.5%** in the Bronx, the highest of any borough. Queens (6.5%) and Staten Island (5.3%) are far lower.
- **The Bronx share doubled** from 12.0% in 2017–18 to 24.5% in 2024–25. Bronx charter enrollment grew 85% while district enrollment fell 23%.
- **Citywide, charter share rose from 10.5% to 15.1%.** About 2.8 points of that came from charter enrollment growing (30%) and 1.9 points from district enrollment falling (14%).
- **35%** of charter students attend one of five networks: Success Academy, KIPP, Achievement First, Uncommon Schools and Ascend. Success Academy alone enrolls 14.2%.
- **132 schools (47%)** don't belong to any of the 24 multi-school networks matched here.

## Outcomes (Class of 2023 graduation rates)
- **88.7%** 4-year graduation rate across 61 standard charter high schools, vs. **83.7%** citywide. 42 of the 61 beat the citywide rate, and 28 graduate 90% or more.
- **82.0%** when 8 extended-time schools are included (schools where 40%+ of students are still enrolled after 4 years). How you treat these schools flips the comparison, so both numbers are shown.
- College acceptance rates aren't published consistently, so the official graduation rate is used instead.

## How the numbers were checked
- Record count matches the source: 281 school rows vs. 281 from the NCES count query.
- Enrollment reconciles: school rows sum to 147,203, matching the NCES aggregate exactly.
- All 281 schools geocoded inside NYC (none dropped), with 0 duplicates and 0 missing enrollment values.
- The 2024–25 values in the yearly trend data match the school-level data exactly.
- Outcome records matched to locations by the city's school code (DBN), not by name; 5 suppressed small cohorts and 1 incomplete record excluded.
- Schema drift handled: in 2019–20 NCES coded the charter field as "1-Yes"/"2-No"; normalized before comparing years.

These checks are recomputed live on the page (Data & method tab).

## Metric definitions
- **Charter share:** charter students ÷ (charter + district students) in the same borough.
- **Network:** inferred by matching school names against 24 multi-school operators. This is a heuristic, not an official field.
- **Share change decomposition:** splits a change in share into charter growth (district enrollment held at its 2017–18 level) and district decline (the rest).
- **4-year graduation rate:** students who entered 9th grade in fall 2019 and earned a diploma by August 2023, weighted by cohort size.
- **Extended-time school:** 40% or more of the cohort still enrolled after 4 years.
- **Grades served:** a school counts as elementary, middle or high if its grade span overlaps that band.

## Known limitations
- 2024–25 is the latest year NCES has published.
- Network matching by name can miss schools whose names don't include the network's name.
- Some school names appear abbreviated in the federal source.
- 2020–21 and 2021–22 fall during COVID-era enrollment swings.

## Next steps
- Cross-check against NYC DOE and NYSED charter directories.
- Replace name matching with official operator data and measure the heuristic's error rate.
- Add college enrollment and 6-year graduation rates.
- Break the trend down by school district and grade level.

## Sources (accessed December 2026)
1. NCES Common Core of Data, 2024–25 school characteristics: [CCD data files](https://nces.ed.gov/ccd/files.asp) · [2024–25 map layer](https://nces.maps.arcgis.com/home/item.html?id=b05af34a43c44a9b86ab45534e9f2724)
2. NCES EDGE school point locations: [EDGE school locations](https://nces.ed.gov/programs/edge/Geographic/SchoolLocations)
3. Query used to pull the data: [NCES map service query](https://services1.arcgis.com/Ua5sjt3LWTPigjyD/ArcGIS/rest/services/School_Characteristics_Current/FeatureServer/1/query?where=LSTATE%3D%27NY%27+AND+CHARTER_TEXT%3D%27Yes%27+AND+NMCNTY+IN+(%27New+York+County%27,%27Kings+County%27,%27Queens+County%27,%27Bronx+County%27,%27Richmond+County%27)&outFields=SCH_NAME,LSTREET1,LZIP,NMCNTY,GSLO,GSHI,TOTAL,LATCOD,LONCOD,SY_STATUS_TEXT&returnGeometry=false&f=json)
4. Trend data, 2017–18 to 2024–25: [NCES yearly data services](https://nces.ed.gov/opengis/rest/services/K12_School_Locations)
5. Graduation outcomes: [NYC DOE graduation results, NYC Open Data](https://data.cityofnewyork.us/d/mjm3-8dw8)
6. High school locations for outcomes: [NYC DOE 2019–2020 school locations](https://data.cityofnewyork.us/d/wg9x-4ke6)
7. Success Academy charter count: [SUNY Charter Schools Institute renewal report (PDF)](https://www.suny.edu/about/leadership/board-of-trustees/meetings/webcastdocs/Success_Academy_Charter_Schools_NYC_Renewal_Recommendation_Report.pdf)
8. Success Academy school count ("network of 59 schools"): [Success Academy careers](https://job-boards.greenhouse.io/successacademycharterschool/jobs/4976197008)
9. Charters vs. campuses citywide: [NYC Charter School Center, 2026–27](https://nyccharterschools.org/?p=17203)

## Built with
One self-contained HTML file: [Leaflet](https://leafletjs.com/) for the map, OpenStreetMap street tiles (no API key needed), and plain JavaScript. No build step.
