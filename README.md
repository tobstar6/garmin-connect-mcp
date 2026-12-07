# Garmin Connect™ MCP server: IcuSync for Garmin Connect™

A hosted MCP (Model Context Protocol) server for Garmin Connect™. Connect your Garmin account to **Claude, ChatGPT, Gemini, Grok** or any AI assistant with MCP connectors, with **official Garmin sign-in (OAuth)**. No install, no Python, no Docker, and no Garmin password.

**MCP URL:** `https://mcp.icusync.icu/garmin`

[Website](https://icusync.icu/garmin-connect) · [Sign up](https://icusync.icu/signup) · [All tools](https://icusync.icu/garmin-connect#read-tools) · [Support](https://icusync.icu/support)

[![IcuSync for Intervals.icu MCP connector on Glama](https://glama.ai/mcp/connectors/icu.icusync/intervals-icu/badges/score.svg)](https://glama.ai/mcp/connectors/icu.icusync/intervals-icu)

Glama checks IcuSync through the Intervals.icu connector, which runs on the same server and sign-in. The Garmin listing shows unhealthy only because its health check needs a linked Garmin account.

> This repository holds documentation only. IcuSync is a hosted service; the server code is not open source.

## Why IcuSync instead of a self-hosted Garmin MCP server?

| | Most Garmin MCP projects | IcuSync |
|---|---|---|
| Sign-in | Your Garmin email and password, stored by the tool | Official Garmin sign-in (OAuth) on Garmin's own page |
| Setup | Python, uv or Docker on your computer | Paste one URL into your AI app |
| Works on phone | No (local only) | Yes: web, desktop, iOS and Android |
| Two-step verification | Often breaks or must be turned off | Keeps working |
| Remove access | Change your Garmin password | Remove IcuSync in your Garmin Connect™ account |
| Sends workouts to your watch | Rarely | Runs, rides, swims and strength |

Why this matters: [Garmin password vs official Garmin sign-in](https://icusync.icu/resources/garmin-password-vs-garmin-sign-in).

## Quick start

1. [Sign up for IcuSync](https://icusync.icu/signup).
2. On your dashboard, choose **Garmin Connect™** and sign in on Garmin's own page.
3. Add `https://mcp.icusync.icu/garmin` to your AI assistant:
   - **Claude:** Settings, Plugins, add a custom connector, paste the URL, then sign in to IcuSync and click **Authorize**. Works on Claude's free plan.
   - **ChatGPT:** add it under Plugins as a custom MCP server, set Authentication to OAuth, then **Authorize**.
   - **Gemini:** in gemini.google.com, Settings, Connected Apps, add a custom app with the URL, then **Authorize**. Type `@IcuSync` in your prompt.
   - **Grok:** add a custom connector at grok.com/connectors, then **Authorize**.
   - **Claude Code:** `claude mcp add --transport http icusync-garmin https://mcp.icusync.icu/garmin`
4. Start a new chat and ask: *"How did I sleep, and am I ready for intervals today?"*

Full guide: [Connect Garmin to Claude, ChatGPT or Any AI](https://icusync.icu/resources/connect-garmin-to-claude-ai).

## Tools (25)

### Read

| Tool | What it does |
|---|---|
| `get_activities` | List your recent activities with time, distance, heart rate, power and device |
| `get_activity_detail` | Laps, intervals, zones, running dynamics, power and exact distance splits for one activity |
| `download_fit_file` | A download link for an activity's original FIT file, kept for 90 days |
| `get_wellness` | Resting and daily HR, HRV, sleep stages, sleep score and breathing rate, naps, steps, distance, floors, calories, intensity minutes and goals, stress and time in each stress level, Body Battery with its level at waking, daily high and low and what changed it, VO2 max and fitness age |
| `get_training_status` | Garmin's training load and Training Effect per session, 7 and 28 day load, running and cycling VO2 max, and fitness age |
| `get_fitness` | Fitness, fatigue and form worked out from your power and heart rate, the same way as Intervals.icu, shown as a chart |
| `get_athlete_settings` | Your FTP, threshold heart rate, max HR and threshold pace for run, ride and swim, with FTP and threshold pace checked against your last 90 days |
| `get_interval_intensity_stats` | Per-interval power or pace stats, plus time spent in a target band |
| `get_pacing_shape` | How effort was spread across a run or ride, including fade and negative splits |
| `get_grade_adjusted_pace` | Your hilly run pace as flat-ground equivalent effort |
| `get_climb_segments` | Climbs in an activity with length, gain, gradient, pace and power |
| `get_ride_power_patterns` | Surges, coasting and variability in a ride's power |
| `get_extended_metrics` | Respiration, temperature, running dynamics and Stryd fields, when recorded |
| `get_best_efforts` | Your fastest 400 m, 1 km, 5 km, 10 km, half and marathon, best power for 5 seconds to an hour, and your pace after a set distance for durability, shown as a chart |
| `get_power_curves` | Best power for every duration over any period, including after a set amount of work for durability, shown as a chart |
| `get_comparable_efforts` | The same reps compared across sessions, with power or pace, heart rate and efficiency over time |
| `get_training_summary` | Totals by sport and week: distance, time, load, calories and time in each zone |
| `get_coaching_file` | Notes your assistant keeps about you, such as planning rules, goals and injuries |
| `get_workouts` | The workouts IcuSync sent to your Garmin calendar, with a chart of their steps |

### Write

| Tool | What it does |
|---|---|
| `push_workout` | Send a structured run, ride or swim with power, pace, heart rate or cadence targets, with a warning when a target is above what you've held recently |
| `push_strength_workout` | Send a strength session with Garmin exercises, sets, reps, weights and rest |
| `edit_workout` | Change a sent workout's steps, name or date, keeping it in place |
| `delete_workout` | Remove a workout IcuSync sent from your Garmin calendar |
| `set_athlete_settings` | Save your real FTP, threshold HR, max HR and threshold pace for analysis and zones |
| `save_coaching_note` | Save or update a note in your coaching file, so every new chat starts with it |

## Good to know

- **No Intervals.icu account needed.** If you also use Intervals.icu, see [intervals-icu-mcp](https://github.com/tobstar6/intervals-icu-mcp).
- **History starts when you connect.** Earlier Garmin history isn't included. [Give your AI your training background](https://icusync.icu/resources/garmin-connect-training-history) instead.
- **Your data:** IcuSync stores your Garmin activities (without GPS) and daily health data for up to 18 months so your AI can read them, and deletes them when you disconnect. [Details](https://icusync.icu/data).
- **Pricing:** $20 USD per year, Intervals.icu and Garmin Connect™ included.

## FAQ

**Is there an official Garmin MCP server?**
As of December 2026, Garmin doesn't publish one. IcuSync is an independent hosted MCP server that connects with official Garmin sign-in.

**Do I need to give IcuSync my Garmin password?**
No. You sign in on Garmin's own page and IcuSync never sees your password.

**Which devices work?**
Any device that syncs to Garmin Connect™. Structured workouts need a watch or bike computer that supports Garmin workouts.

---

Garmin and Garmin Connect are trademarks of Garmin Ltd. or its subsidiaries. IcuSync is not affiliated with or endorsed by Garmin. Made by Tobstar Pty Ltd, Melbourne, Australia.
