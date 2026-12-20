# MVP Prototype: Scope, Limitations & Roadmap

*Milestone review of the first working prototype. The finished dashboard is live at [bay-view.github.io](https://bay-view.github.io/).*

**Prototype:** [amirr-k.github.io/CSE194-Demo](https://amirr-k.github.io/CSE194-Demo/)

![Bay Area Housing & Demographics Explorer, MVP prototype](images/mvp-prototype.jpg)

## Current Capabilities

The demographic explorer contains information about the 9 Bay Area counties about population data and race breakdowns for years between 2000 and 2025. The counties with higher population counts increase in more intense shades of brown for counties with higher populations. The housing explorer shows information about median home values and median gross rent over the same time period. The map increases in more intense shades of red for counties with higher median home values. You can scrub through the years from 2000 to 2025 to focus on individual years or click the play button to have the website iterate through the years for you.

## Known Limitations

- Display tech company HQ + year established
- Display an accurate map of the bay area, include roads, without API key watermark

## Roadmap

- Add markers where and when big companies are established
- Add citations for relevant demographic and housing cost data somewhere on the website
- Evaluate whether subcounty data is worth the tradeoff of having less fine grained demographic information.
- Add more metrics regarding housing cost, price of living, etc.
- Add more interesting demographic/housing data if time permits
- Build a robust and accurate map rather than porting over a general basemap
- Change the color scheme?
- Deploy using agreed domain
