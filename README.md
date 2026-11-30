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

1. Export member data from Teamo (CSV or Excel).
2. Open `https://hackney-rugby-football-club.github.io/Juniors/?admin` → **Rules & data**.
3. Choose **Start of season** (August export, tick *Roll up one age grade*) or **Latest in-season export**.
4. **Import Teamo file**. Check the import report — especially *Groups not matched to a team*.
5. **Download data.json**, then upload it to this repository (Add file → Upload files → Commit).
6. The site republishes within 1–2 minutes.

Never commit a Teamo CSV to this repository. It is public and the CSV contains personal data.

## Scoring (Teamo-measurable categories)

- **Playing numbers** — 5 points for a start-of-season squad above 25, plus 1 per player above 25.
- **New players** — U7–U11: 1 pt per boy, 5 per girl. U12+: 3 pts per boy, 5 per girl.
  Net increase per team since the start-of-season export.
- **Volunteers** — 1 point per volunteer: anyone with a staff role on the team in Teamo, counted once per person.
- **Players per coach** — total players ÷ coaches (Squads & volunteers tab).
- **% to target** — current players ÷ squad target; girls % uses the girls target.

Team bins, values points, committee member and club-day volunteer points are not scored.

## Import rules (Teamo export format)

- Staff markers `(Coach)` → coach, `(Manager)` → team manager; `First Aider` column → first aider.
- Team names with school years (`U10/Y5 Mixed`, `U12/Y6+Y7girls`) are matched by stripping the `/Yn` part.
- Club-officer and supporter markers on teams (`CSO`, `Club Chair`, `Supporter`) are not counted. Other unrecognised role markers count as other volunteers.
- Player = a plain age-grade team name in Teams/Groups (e.g. `U14 Boys`), aged 18 or under.
- Team staff = a team name with a `(M)` or `(C)` marker (e.g. `U14 Boys(M)`). Role from club groups:
  in `Team Manager` → team manager; else in `Junior Coaches` → coach; else other volunteer.
  In `First Aiders` → also counted as a first aider. One role per person per team.
- Volunteers on more than one age-grade team count once, on their home team: a team where they coach, preferring their
  own child's team (from Teamo relationship text); otherwise the first listed, flagged in the import report.
- Exceptions (`HOME_TEAM_EXCEPTIONS` in `index.html`) override the rule. Currently: Mary Impey → U6 team manager (CSO); Connor Linskey → U7 coach.
- Relationship text (`Father of … (U9 Mixed)`) and `- Club Teamo Admin` are ignored.
- Dual registrations are counted once per team.
- Roll-up (pre-season exports): U6→U7 … U10→U11, U11 Mixed boys→U12 Boys, U11 Mixed girls and U12girls→U12 Girls,
  U12 Boys→U13 … U15→U16. Colts is dormant this season.

Current baseline: Teamo export of 24 September 2026 (2026/27 teams, no roll-up). Gender joined by Teamo Id from the 22 September 2026 export;
one U9 player confirmed as male by the Chair of Juniors; one adult in U8 is excluded.
U6 Mixed is shown with no squad or girls target and is excluded from % to target.

Team targets and Teamo name mappings are in the `TEAMS` block at the top of the script in `index.html`.
