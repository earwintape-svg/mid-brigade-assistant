# Mid Brigade Personal Fantasy Assistant

A personal, single-user, non-commercial hobby project built by an individual Yahoo Fantasy Basketball player for his own use.

## What it does

The assistant reads data from my own Yahoo Fantasy Basketball league (Fantasy Doomers, league ID 203580, 10 teams, head-to-head categories) and produces a daily analysis briefing for me, covering:

- My team roster and player injury status
- Weekly matchup scores and category margins
- League transactions (adds, drops, trades)
- The free agent player pool and waiver status
- League standings

The briefing is delivered to me privately each morning during the season. The tool is read-only: it never makes roster moves, adds, drops, trades, or lineup changes.

## Data access requested

Read-only access to the Yahoo Fantasy Sports API, limited to my own league:

- League settings and standings
- Team rosters
- Weekly scoreboard and matchup detail
- League transactions
- Free agent and player status lookups

Expected volume is low: one automated briefing run per day plus occasional on-demand checks, a few dozen API calls per day at most. Single user (the league member who owns the account), single league, personal use only. No Yahoo data is redistributed, published, or sold, and the project has no commercial use of any kind.

## About the project

- Owner: an individual hobbyist (no company or business behind this project)
- Users: 1 (the owner)
- Distribution: none; this repository is the project page for API access review purposes
- Status: Yahoo Fantasy Sports API access application submitted December 2026; integration work begins if access is approved
