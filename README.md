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
| 2026-12-08 | Appleton, WI | Clear | 30°F (feels 23°) | 41° / 28° | 0% | 9 mph | 90% | 07:16 / 16:14 |
| 2026-12-08 | Chicago, IL | Overcast | 32°F (feels 23°) | 43° / 32° | 0% | 12 mph | 81% | 07:05 / 16:19 |
| 2026-12-08 | Denver, CO | Clear | 18°F (feels 9°) | 38° / 18° | 0% | 7 mph | 64% | 07:08 / 16:35 |
| 2026-12-07 | Appleton, WI | Overcast | 31°F (feels 21°) | 37° / 31° | 0% | 15 mph | 70% | 07:15 / 16:14 |
| 2026-12-07 | Chicago, IL | Overcast | 31°F (feels 23°) | 39° / 31° | 0% | 18 mph | 79% | 07:04 / 16:19 |
| 2026-12-07 | Denver, CO | Overcast | 18°F (feels 10°) | 40° / 18° | 0% | 7 mph | 72% | 07:07 / 16:35 |
| 2026-12-06 | Appleton, WI | Light rain | 42°F (feels 39°) | 44° / 33° | 91% | 17 mph | 100% | 07:14 / 16:14 |
| 2026-12-06 | Chicago, IL | Heavy rain | 49°F (feels 45°) | 50° / 37° | 100% | 17 mph | 97% | 07:03 / 16:19 |
| 2026-12-06 | Denver, CO | Snow | 30°F (feels 24°) | 35° / 26° | 66% | 11 mph | 92% | 07:06 / 16:35 |
