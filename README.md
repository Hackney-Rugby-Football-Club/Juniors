# Hackney RFC — Junior Recruitment Tools

Static web tools supporting the Junior Recruitment Plan 2026/27. No build step, no
dependencies, no server. Each page is a single self-contained HTML file.

**Live site:** https://HACKNEY-ORG.github.io/Recruitment-tracker/

## Pages

| File | Tool | Used by |
|---|---|---|
| `index.html` | Landing page linking both tools | Everyone |
| `bring-a-friend.html` | Prospect tracker — logs friends brought by players and parents, from first contact to joining | Team managers, parents |
| `team-points.html` | Team points and recruitment tracker — squad numbers, new players, volunteers, bin checks, values points, live ladder | Team managers, Club Safeguarding Officer, Chair of Juniors |

## Data handling

Both tools store data in the browser's local storage, on the device being used.

- Nothing is sent to a server. There is no database and no account.
- Data is **not shared between managers or devices**. A manager updating on a phone
  will not see those entries on a laptop.
- Clearing browser data, or using private browsing, loses the entries.
- **The exported file is the record copy.** Managers export at the end of each month
  and send the file to the Chair of Juniors, who holds the consolidated position.

Bring a Friend holds initials only for prospects who are not yet members — no full
names, no contact details. Team Points holds the names of registered players, who are
already recorded in GMS and Teamo.

## Age grades in Team Points 2026/27

U7, U8, U9, U10, U11 Mixed · U12 Girls · U12, U13, U14, U15, U16 Boys.

No U6 age grade and no Colts side this season. The Colts entry is retained in the code
in `team-points.html` (`dormant:true`, no numbers) so the team can be switched back on
without rebuilding: set `dormant:false` and enter `start`, `target` and `girlsTarget`.

Start-of-season numbers are pre-populated from the Teamo export of August 2026 and
assume every 2025/26 player rolls up one age grade and re-registers. Team managers
confirm the real figure in September.

## Scoring rules

Taken from the club scoring sheet without amendment.

- **Playing numbers at start of season** — 5 points for a squad above 25, plus 1 point
  for every player above 25.
- **New players joined** — U7 to U11: 1 point per boy, 5 points per girl. U12 and above:
  3 points per boy, 5 points per girl. The player must be registered on GMS and Teamo
  and be paying subs or holding a bursary.
- **Volunteers** — 5 points for a team manager plus 3 or more coaches. 5 points for a
  committee member. 1 point per volunteer helping on club days, cafe and similar.
- **Team bins** — 1 point each month for all equipment retained in the bin with the
  correct number of balls, bibs and other kit.
- **Values** — points awarded each month by the Club Safeguarding Officer for anyone
  living the club values.

## Editing

Open the HTML file and edit directly. Team definitions, targets and scoring rules are
in the `Reference data` and `Scoring` blocks near the top of the script in
`team-points.html`. Committing to `main` republishes the site within a minute or two.

---

Hackney Rugby Football Club Ltd (06917207) · Registered Charity 1131238 ·
Spring Hill, London E5 9BL
