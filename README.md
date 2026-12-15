# daily-log

[![Deploy weather page](https://github.com/zkm/daily-log/actions/workflows/pages.yml/badge.svg)](https://github.com/zkm/daily-log/actions/workflows/pages.yml)
[![Backup](https://github.com/zkm/daily-log/actions/workflows/backup.yml/badge.svg)](https://github.com/zkm/daily-log/actions/workflows/backup.yml)
[![live page](https://img.shields.io/website?url=https%3A%2F%2Fzkm.github.io%2Fdaily-log%2F&label=live%20page)](https://zkm.github.io/daily-log/)

![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![jq](https://img.shields.io/badge/jq-5A5A5A)
![Data: Open-Meteo](https://img.shields.io/badge/data-Open--Meteo-0F7EC2)

Weather for Appleton, WI; Chicago, IL; and Denver, CO, logged automatically every morning at 6:00 AM Central from [Open-Meteo](https://open-meteo.com/).
"Morning" is the reading at log time (5:00 AM in Denver); sunrise/sunset are local to each city.
🌤️ **Live page: https://zkm.github.io/daily-log/**

The table shows the last 7 days, newest first. The full history is in [`weather.csv`](weather.csv) and on the live page.

| Date | City | Conditions | Morning | High / Low | Rain chance | Max wind | Humidity | Sunrise / Sunset |
|------|------|------------|---------|------------|-------------|----------|----------|------------------|
| 2026-12-15 | Appleton, WI | Mostly clear | 21°F (feels 12°) | 30° / 17° | 1% | 8 mph | 75% | 07:22 / 16:15 |
| 2026-12-15 | Chicago, IL | Snow | 29°F (feels 22°) | 34° / 27° | 48% | 8 mph | 85% | 07:11 / 16:20 |
| 2026-12-15 | Denver, CO | Snow | 22°F (feels 13°) | 54° / 22° | 3% | 19 mph | 60% | 07:13 / 16:36 |
| 2026-12-14 | Appleton, WI | Overcast | 21°F (feels 15°) | 33° / 20° | 1% | 6 mph | 81% | 07:21 / 16:15 |
| 2026-12-14 | Chicago, IL | Snow | 33°F (feels 26°) | 40° / 31° | 46% | 14 mph | 68% | 07:10 / 16:20 |
| 2026-12-14 | Denver, CO | Overcast | 27°F (feels 19°) | 37° / 24° | 1% | 11 mph | 35% | 07:13 / 16:36 |
| 2026-12-13 | Appleton, WI | Overcast | 30°F (feels 21°) | 38° / 26° | 0% | 18 mph | 71% | 07:20 / 16:14 |
| 2026-12-13 | Chicago, IL | Overcast | 32°F (feels 25°) | 42° / 31° | 22% | 14 mph | 86% | 07:09 / 16:19 |
| 2026-12-13 | Denver, CO | Overcast | 22°F (feels 13°) | 36° / 19° | 1% | 9 mph | 41% | 07:12 / 16:35 |
| 2026-12-12 | Appleton, WI | Heavy drizzle | 36°F (feels 28°) | 50° / 32° | 46% | 18 mph | 81% | 07:20 / 16:14 |
| 2026-12-12 | Chicago, IL | Light drizzle | 36°F (feels 27°) | 54° / 35° | 37% | 20 mph | 79% | 07:08 / 16:19 |
| 2026-12-12 | Denver, CO | Overcast | 26°F (feels 18°) | 35° / 22° | 14% | 15 mph | 39% | 07:11 / 16:35 |
| 2026-12-11 | Appleton, WI | Overcast | 29°F (feels 21°) | 35° / 28° | 4% | 9 mph | 84% | 07:19 / 16:14 |
| 2026-12-11 | Chicago, IL | Overcast | 30°F (feels 22°) | 41° / 29° | 2% | 10 mph | 82% | 07:08 / 16:19 |
| 2026-12-11 | Denver, CO | Overcast | 33°F (feels 25°) | 62° / 32° | 3% | 12 mph | 57% | 07:10 / 16:35 |
| 2026-12-10 | Appleton, WI | Overcast | 32°F (feels 26°) | 39° / 31° | 10% | 10 mph | 93% | 07:18 / 16:14 |
| 2026-12-10 | Chicago, IL | Overcast | 31°F (feels 24°) | 45° / 31° | 10% | 12 mph | 86% | 07:07 / 16:19 |
| 2026-12-10 | Denver, CO | Partly cloudy | 29°F (feels 21°) | 58° / 28° | 0% | 10 mph | 69% | 07:10 / 16:35 |
| 2026-12-09 | Appleton, WI | Overcast | 29°F (feels 22°) | 42° / 27° | 0% | 9 mph | 89% | 07:17 / 16:14 |
| 2026-12-09 | Chicago, IL | Overcast | 31°F (feels 24°) | 43° / 31° | 0% | 8 mph | 88% | 07:06 / 16:19 |
| 2026-12-09 | Denver, CO | Partly cloudy | 32°F (feels 24°) | 48° / 28° | 1% | 20 mph | 52% | 07:09 / 16:35 |
