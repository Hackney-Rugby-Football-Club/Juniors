# Hackney RFC Dashboard — Juniors 2026/27

Live site: https://hackney-rugby-football-club.github.io/Juniors/

Read-only dashboard. All figures come from Teamo member exports imported by the Chair of Juniors.
There is no manual entry by team managers.

## Files

| File | Purpose |
|---|---|
| `index.html` | Hackney RFC Dashboard: Team Table (with scoring rules), Data, Targets |
| `data.json` | Published figures (aggregated counts per team — no names or personal data) |
| `team-points.html` | Redirect to `index.html` for old links |

If `data.json` is absent, the page shows the built-in August 2026 start-of-season baseline.

## Updating the figures (Chair of Juniors)

1. Export member data from Teamo (CSV or Excel).
2. Open `https://hackney-rugby-football-club.github.io/Juniors/?admin` → **Targets**.
3. Choose **Start of season** (August export, tick *Roll up one age grade*) or **Latest in-season export**.
4. **Import Teamo file**. Check the import report — especially *Groups not matched to a team*.
5. **Download data.json**, then upload it to this repository (Add file → Upload files → Commit).
6. The site republishes within 1–2 minutes.

Never commit a Teamo CSV to this repository. It is public and the CSV contains personal data.

## Scoring

- **Net new player points** — U6–U11: 1 pt per new boy, 3 pts per new girl. U12+: 3 pts per new player.
  Net increase per team and gender since the start-of-season export.
- **Volunteers** — 1 pt per volunteer with a staff role on the team in Teamo, counted once, on their home team.
- **Coaching ratio** — 5 pts when players per coach meets the RFU recommended minimum adult:child ratio
  (RFU Safeguarding Policy): 1:6 U6–U7 (under 7), 1:8 U8–U9 (aged 7–8), 1:10 U10+ (aged 9+).
- **First aid** — 2 pts when the team has at least one first aider who is not one of its coaches.
- **Committee** — 2 pts per committee member (Junior Committee, Senior Committee, Exec, Trustees) to their home team:
  their volunteer home team, else their child's team (youngest child's team if more than one).
- **% to target** — current players ÷ squad target; girls % uses the girls target.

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
- Exceptions (`HOME_TEAM_EXCEPTIONS` in `index.html`) override the rule. Currently: Mary Impey → U7 team manager (non-CSO role); Connor Linskey → U7 coach; Alison Quinn → not counted; Aileen Brennan → committee role not counted.
- Relationship text (`Father of … (U9 Mixed)`) and `- Club Teamo Admin` are ignored.
- Girls registered to both U11 Mixed and U12 Girls count in U12 Girls only. Other dual registrations count once per team. Duplicate player records (same RFU ID if exported, otherwise same first name and DoB, on a team) are counted once.
- Roll-up (pre-season exports): U6→U7 … U10→U11, U11 Mixed boys→U12 Boys, U11 Mixed girls and U12girls→U12 Girls,
  U12 Boys→U13 … U15→U16. Colts is dormant this season.

Current baseline: Teamo export of 24 September 2026 (2026/27 teams, no roll-up). Gender joined by Teamo Id from the 22 September 2026 export;
one U9 player confirmed as male by the Chair of Juniors; one adult in U8 is excluded.
U6 Mixed is shown with no squad or girls target and is excluded from % to target.

Team targets and Teamo name mappings are in the `TEAMS` block at the top of the script in `index.html`.

Rule amendments are logged in `RULE_CHANGES` in `index.html` (not shown on the site).
