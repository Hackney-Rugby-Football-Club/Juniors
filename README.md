# Hackney RFC — Junior Team Points 2026/27

Live site: https://hackney-rugby-football-club.github.io/Juniors/

Read-only dashboard. All figures come from Teamo member exports imported by the Chair of Juniors.
There is no manual entry by team managers.

## Files

| File | Purpose |
|---|---|
| `index.html` | Dashboard: points ladder, % to target, squads and volunteers |
| `data.json` | Published figures (aggregated counts per team — no names or personal data) |
| `team-points.html` | Redirect to `index.html` for old links |

If `data.json` is absent, the page shows the built-in August 2026 start-of-season baseline.

## Updating the figures (Chair of Juniors)

1. Export member data from Teamo as CSV.
2. Open `https://hackney-rugby-football-club.github.io/Juniors/?admin` → **Rules & data**.
3. Choose **Start of season** (August export, tick *Roll up one age grade*) or **Latest in-season export**.
4. **Import Teamo CSV**. Check the import report — especially *Groups not matched to a team*.
5. **Download data.json**, then upload it to this repository (Add file → Upload files → Commit).
6. The site republishes within 1–2 minutes.

Never commit a Teamo CSV to this repository. It is public and the CSV contains personal data.

## Scoring (Teamo-measurable categories)

- **Playing numbers** — 5 points for a start-of-season squad above 25, plus 1 per player above 25.
- **New players** — U7–U11: 1 pt per boy, 5 per girl. U12+: 3 pts per boy, 5 per girl.
  Net increase per team since the start-of-season export.
- **Volunteers** — 5 points for a team manager plus 3 or more coaches on Teamo.
- **% to target** — current players ÷ squad target; girls % uses the girls target.

Team bins, values points, committee member and club-day volunteer points are not scored.

## Import rules

- Player = a Teams/Groups entry that is exactly a team name, aged 18 or under.
- Volunteer = a team name carrying a role marker (e.g. `U9 Mixed (Coach)`): manager → team manager,
  coach → coach, first aid → first aider, anything else → other volunteer. A `First Aider` = Yes column
  also counts the person as a first aider for their team.
- Entries containing "of" (e.g. `Parent of …`) are ignored. Dual registrations are counted once per team.
- Roll-up (pre-season exports): U6→U7 … U10→U11, U11 Mixed boys→U12 Boys, U11 Mixed girls and U12girls→U12 Girls,
  U12 Boys→U13 … U15→U16. Colts is dormant this season.

Team targets and Teamo name mappings are in the `TEAMS` block at the top of the script in `index.html`.
