# Wheelchair Basketball Lineup Calculator

[Open the calculator](https://wcbb.francoisfried.com/)

A free, responsive, browser-based tool for planning wheelchair basketball lineups and managing team rosters. No account or installation is required.

## Lineup calculator

The calculator supports NWBA adult Divisions I, II, and III; NWBA Intercollegiate and Women's Divisions; and IWBF official competitions.

You can select up to five distinct players, each assigned a point value reflecting their functional ability. The NWBA classifies players from 1.0 to 4.5 points, with lower numbers indicating greater impairment and higher numbers indicating less. The calculator shows the base classification total against the selected rules' standard limit: 15.0 for NWBA adult Divisions I–III and Women's Division, and 14.0 for NWBA Intercollegiate and IWBF. Intercollegiate play defaults to the five-player 14.0-point limit; an optional short-lineup check uses the 11.0-point limit for four or fewer players. Division III also limits lineups to two players classified 3.5 or higher. NWBA policy includes a one-point classification reduction for women playing on men's teams and a 16-point allowance for adult lineups with a woman on court. The calculator does not apply either adjustment; consult the current event rules before relying on the result for eligibility. This tool checks base limits and is not an official eligibility determination.

The lineup summary updates automatically with the current total, active point limit, remaining or excess points, a progress indicator, and lineup status. Division III also displays the number of selected players classified 3.5 or higher. The short-lineup option is available only for intercollegiate lineups with fewer than five players and resets when five players are selected or the division changes.

Rule sources: [National Wheelchair Basketball Association (NWBA)](https://www.nwba.org/) and [International Wheelchair Basketball Federation (IWBF)](https://www.iwbf.org/). Consult the official governing bodies for current competition rules, classification requirements, and division-specific regulations.

## Team roster

New visitors start with an empty player list. Add, edit, and remove players in the browser, or choose **Brooks Ballers DIII** from **Load a team roster**. Loading this roster selects NWBA Adult Division III. If your list already contains players, you can confirm the replacement or cancel to keep your list and division. **Remove all players** also asks for confirmation. The player list is collapsible and displays the roster count; it expands automatically when you add a player manually.

The browser saves your roster (including an empty list) and division locally. Selected lineup slots are not saved between visits. Use CSV export to back up or transfer your roster to another browser or device. Jersey numbers are optional and shown for reference. Only classifications count toward the total.

Classification is selected from the eight IWBF/NWBA classes: 1.0, 1.5, 2.0, 2.5, 3.0, 3.5, 4.0, and 4.5. Additional classification labels, such as AB, are not supported.

## CSV rosters

**Download roster template** gives you a UTF-8 CSV with three fictional players. Replace the examples with your players and keep the header row in this order:

```csv
Player Name,Jersey Number,Classification
```

Coaches can also choose **Import roster** and open a team roster CSV downloaded directly from the NWBA website. The calculator recognizes the headers, joins `First Name` and `Last Name`, and imports `Jersey #` and `Classification`. Those four columns can appear in any order. Other columns, including `Shirt Size`, `Competition Gender`, `Classification Status`, `Participation Status`, and `SafeSport Expire Date`, are discarded.

Both formats support 1–50 players from a file up to 10 KB (10,240 bytes). Player names must be 1–80 characters, and classifications must be one of the eight values listed above. Use 1–3 digits for a jersey number, leave it blank, or enter `N/A` to store an empty value. Quote fields containing commas or double quotes, and write a double quote inside a quoted field as `""`. Formula-like names, control characters, and line breaks within fields are rejected.

The browser checks the entire file before offering to replace an existing roster. Cancel to keep your players. An import keeps your selected division and saves the new roster in this browser.

**Export roster** downloads the current players in the three-column calculator format, with an empty field for any missing jersey number. Jersey numbers keep their leading zeros in the CSV. Export prefixes formula-like fields with an apostrophe for spreadsheet safety. Both imports and downloads run entirely in your browser. No roster data entered or imported by a visitor is uploaded to a server. Preconfigured team rosters are public JSON files in this repository.

## Architecture and deployment

- Static HTML, CSS, and vanilla JavaScript in `index.html`; no framework, build step, backend, database, or external runtime dependencies.
- Responsive layout for desktop and mobile browsers.
- Hosted on GitHub Pages at [wcbb.francoisfried.com](https://wcbb.francoisfried.com/), with the custom domain defined in `CNAME`.
- Search metadata includes a canonical URL, Open Graph and Twitter sharing metadata, a social preview image, free-access WebApplication structured data, `robots.txt`, and `sitemap.xml`.
- No analytics or tracking scripts are included in the application.

## Adding a team

Copy [the Brooks Ballers roster](data/teams/brooks-ballers-diii.json) to `data/teams/<team-slug>.json`. Set `division` to a lineup rules value from `index.html`. Give each player a unique string `id`, a `name`, a jersey `number` as a string, and a numeric classification `value`. Add an option to the `teamRoster` selector in `index.html` with the slug as its value and the team name as its label.

## Local development

Run `python3 -m http.server` from the repository root and open `http://localhost:8000/`. Serving the files over HTTP allows the preset roster JSON to load correctly.

Developed by [Francois Fried](https://francoisfried.com/).
