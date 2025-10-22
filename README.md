# Auto-Generated Application

## Summary
Your assigned company: Bio-Techne (TECH), CIK 0000842023.

Fetch https://data.sec.gov/api/xbrl/companyconcept/CIK0000842023/dei/EntityCommonStockSharesOutstanding.json (set a descriptive User-Agent per SEC guidance).
Read `.entityName`. Filter `.units.shares[]` for entries whose `fy` > "2020" and
includes a numeric `val`.
Save `data.json` with this structure:
`{"entityName": "Bio-Techne", "max": {"val": ..., "fy": ...}, "min": {"val": ..., "fy": ...}}`
where `max` and `min` refer to the highest and lowest `.val`. Break ties however you like.

Render a visually appealing `index.html` where:
- `<title>` and `<h1>` must include the live `entityName`.
- The max/min figures are clearly marked with these IDs:
  `share-entity-name`,
  `share-max-value`, `share-max-fy`,
  `share-min-value`, `share-min-fy`.

If the page is opened as `index.html?CIK=0001018724` (or any other 10-digit CIK),
`fetch()` from the SEC endpoint for that CIK using any proxy, e.g. AIPipe,
replace every ID listed above and the title and H1 without reloading the page.

Also commit the attachment uid.txt as-is.

## Setup
1. Clone this repository
2. Open `index.html` in a web browser
3. The application runs entirely in the browser

## Usage
The application is deployed at GitHub Pages and can be accessed directly.

## Features
This application was generated to meet the following requirements:
1. Each required file exists on GitHub
2. uid.txt matches the attached uid.txt
3. LICENSE contains the MIT License text
4. data.json exists and is valid JSON
5. data.json has 'entityName' field matching 'Bio-Techne'
6. data.json has 'max' object with 'val' (number) and 'fy' (string) fields
7. data.json has 'min' object with 'val' (number) and 'fy' (string) fields
8. data.json max.fy and min.fy are both > '2020'
9. data.json max.val is greater than or equal to min.val
10. index.html exists
11. index.html <title> contains the entityName from data.json
12. index.html <h1 id='share-entity-name'> contains the entityName from data.json
13. index.html contains element with id='share-max-value' displaying max.val
14. index.html contains element with id='share-max-fy' displaying max.fy
15. index.html contains element with id='share-min-value' displaying min.val
16. index.html contains element with id='share-min-fy' displaying min.fy
17. index.html fetches data.json using fetch('https://data.sec.gov/api/xbrl/companyconcept/CIK0000842023/dei/EntityCommonStockSharesOutstanding.json')
18. index.html supports ?CIK= query parameter to fetch alternate company data
19. index.html dynamically updates all elements when ?CIK= is provided

## Code Explanation
- **index.html**: Main application file containing HTML, CSS, and JavaScript
- All dependencies are loaded via CDN for zero-configuration deployment
- The application is fully self-contained and requires no build process

## License
MIT License - See LICENSE file for details
