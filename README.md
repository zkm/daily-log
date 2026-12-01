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
| 2026-12-01 | Appleton, WI | Overcast | 32°F (feels 25°) | 41° / 27° | 7% | 11 mph | 90% | 07:09 / 16:16 |
| 2026-12-01 | Chicago, IL | Overcast | 31°F (feels 24°) | 40° / 31° | 1% | 9 mph | 85% | 06:58 / 16:20 |
| 2026-12-01 | Denver, CO | Overcast | 36°F (feels 27°) | 57° / 33° | 0% | 8 mph | 38% | 07:02 / 16:35 |
| 2026-11-30 | Appleton, WI | Overcast | 32°F (feels 25°) | 36° / 28° | 1% | 10 mph | 69% | 07:08 / 16:16 |
| 2026-11-30 | Chicago, IL | Overcast | 32°F (feels 25°) | 40° / 31° | 0% | 9 mph | 82% | 06:57 / 16:20 |
| 2026-11-30 | Denver, CO | Overcast | 28°F (feels 19°) | 61° / 26° | 0% | 11 mph | 56% | 07:01 / 16:36 |
| 2026-11-29 | Appleton, WI | Overcast | 33°F (feels 26°) | 42° / 31° | 3% | 12 mph | 88% | 07:07 / 16:16 |
| 2026-11-29 | Chicago, IL | Drizzle | 41°F (feels 37°) | 48° / 34° | 71% | 17 mph | 91% | 06:56 / 16:21 |
| 2026-11-29 | Denver, CO | Overcast | 24°F (feels 17°) | 52° / 23° | 0% | 10 mph | 77% | 07:00 / 16:36 |
| 2026-11-28 | Appleton, WI | Overcast | 36°F (feels 29°) | 51° / 31° | 23% | 10 mph | 74% | 07:05 / 16:17 |
| 2026-11-28 | Chicago, IL | Overcast | 33°F (feels 26°) | 49° / 33° | 5% | 12 mph | 81% | 06:55 / 16:21 |
| 2026-11-28 | Denver, CO | Light drizzle | 45°F (feels 38°) | 60° / 32° | 23% | 24 mph | 45% | 06:58 / 16:36 |
| 2026-11-27 | Appleton, WI | Overcast | 33°F (feels 24°) | 46° / 30° | 4% | 13 mph | 67% | 07:04 / 16:17 |
| 2026-11-27 | Chicago, IL | Light rain | 41°F (feels 32°) | 42° / 33° | 96% | 23 mph | 90% | 06:54 / 16:21 |
| 2026-11-27 | Denver, CO | Overcast | 43°F (feels 34°) | 62° / 37° | 1% | 16 mph | 35% | 06:57 / 16:37 |
| 2026-11-26 | Appleton, WI | Overcast | 36°F (feels 29°) | 42° / 31° | 0% | 15 mph | 80% | 07:03 / 16:18 |
| 2026-11-26 | Chicago, IL | Light rain | 41°F (feels 31°) | 46° / 39° | 87% | 22 mph | 78% | 06:53 / 16:22 |
| 2026-11-26 | Denver, CO | Overcast | 25°F (feels 18°) | 61° / 24° | 0% | 7 mph | 55% | 06:56 / 16:37 |
| 2026-11-25 | Appleton, WI | Overcast | 20°F (feels 13°) | 35° / 20° | 0% | 8 mph | 84% | 07:02 / 16:18 |
| 2026-11-25 | Chicago, IL | Overcast | 34°F (feels 24°) | 41° / 33° | 3% | 17 mph | 63% | 06:52 / 16:22 |
| 2026-11-25 | Denver, CO | Overcast | 25°F (feels 19°) | 48° / 25° | 0% | 6 mph | 54% | 06:55 / 16:38 |
