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
| 2026-12-22 | Appleton, WI | Light rain | 41°F (feels 34°) | 53° / 34° | 24% | 15 mph | 93% | 07:26 / 16:18 |
| 2026-12-22 | Chicago, IL | Light drizzle | 49°F (feels 44°) | 55° / 39° | 15% | 16 mph | 92% | 07:15 / 16:23 |
| 2026-12-22 | Denver, CO | Overcast | 25°F (feels 16°) | 32° / 20° | 33% | 9 mph | 53% | 07:18 / 16:39 |
| 2026-12-21 | Appleton, WI | Overcast | 30°F (feels 24°) | 37° / 30° | 3% | 9 mph | 79% | 07:26 / 16:17 |
| 2026-12-21 | Chicago, IL | Overcast | 30°F (feels 23°) | 42° / 30° | 1% | 13 mph | 81% | 07:14 / 16:22 |
| 2026-12-21 | Denver, CO | Overcast | 42°F (feels 33°) | 62° / 34° | 3% | 16 mph | 27% | 07:17 / 16:38 |
| 2026-12-20 | Appleton, WI | Light drizzle | 32°F (feels 25°) | 43° / 31° | 30% | 11 mph | 81% | 07:25 / 16:17 |
| 2026-12-20 | Chicago, IL | Overcast | 31°F (feels 24°) | 46° / 31° | 8% | 10 mph | 85% | 07:14 / 16:22 |
| 2026-12-20 | Denver, CO | Overcast | 42°F (feels 34°) | 66° / 37° | 0% | 10 mph | 29% | 07:17 / 16:38 |
| 2026-12-19 | Appleton, WI | Overcast | 21°F (feels 12°) | 36° / 17° | 10% | 15 mph | 80% | 07:25 / 16:16 |
| 2026-12-19 | Chicago, IL | Overcast | 21°F (feels 13°) | 37° / 19° | 2% | 15 mph | 88% | 07:13 / 16:21 |
| 2026-12-19 | Denver, CO | Overcast | 49°F (feels 41°) | 61° / 40° | 0% | 18 mph | 33% | 07:16 / 16:37 |
| 2026-12-18 | Appleton, WI | Overcast | 28°F (feels 20°) | 32° / 25° | 0% | 11 mph | 74% | 07:24 / 16:16 |
| 2026-12-18 | Chicago, IL | Overcast | 31°F (feels 24°) | 35° / 25° | 0% | 10 mph | 83% | 07:13 / 16:21 |
| 2026-12-18 | Denver, CO | Overcast | 26°F (feels 17°) | 54° / 24° | 0% | 10 mph | 35% | 07:15 / 16:37 |
| 2026-12-17 | Appleton, WI | Snow | 30°F (feels 24°) | 33° / 28° | 50% | 11 mph | 92% | 07:23 / 16:15 |
| 2026-12-17 | Chicago, IL | Overcast | 29°F (feels 22°) | 37° / 28° | 58% | 10 mph | 78% | 07:12 / 16:21 |
| 2026-12-17 | Denver, CO | Overcast | 22°F (feels 13°) | 48° / 19° | 1% | 8 mph | 43% | 07:15 / 16:37 |
| 2026-12-16 | Appleton, WI | Overcast | 13°F (feels 5°) | 27° / 12° | 7% | 10 mph | 86% | 07:23 / 16:15 |
| 2026-12-16 | Chicago, IL | Overcast | 18°F (feels 8°) | 29° / 17° | 3% | 10 mph | 77% | 07:11 / 16:20 |
| 2026-12-16 | Denver, CO | Overcast | 28°F (feels 17°) | 44° / 24° | 2% | 14 mph | 29% | 07:14 / 16:36 |
