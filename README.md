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
| 2026-12-06 | Appleton, WI | Light rain | 42°F (feels 39°) | 44° / 33° | 91% | 17 mph | 100% | 07:14 / 16:14 |
| 2026-12-06 | Chicago, IL | Heavy rain | 49°F (feels 45°) | 50° / 37° | 100% | 17 mph | 97% | 07:03 / 16:19 |
| 2026-12-06 | Denver, CO | Snow | 30°F (feels 24°) | 35° / 26° | 66% | 11 mph | 92% | 07:06 / 16:35 |
| 2026-12-05 | Appleton, WI | Light drizzle | 43°F (feels 36°) | 46° / 42° | 19% | 12 mph | 96% | 07:13 / 16:14 |
| 2026-12-05 | Chicago, IL | Light drizzle | 51°F (feels 50°) | 54° / 49° | 5% | 10 mph | 94% | 07:02 / 16:19 |
| 2026-12-05 | Denver, CO | Snow | 32°F (feels 27°) | 39° / 32° | 48% | 11 mph | 89% | 07:05 / 16:35 |
| 2026-12-04 | Appleton, WI | Light rain | 47°F (feels 42°) | 49° / 44° | 95% | 11 mph | 98% | 07:12 / 16:15 |
| 2026-12-04 | Chicago, IL | Rain | 47°F (feels 41°) | 55° / 47° | 94% | 14 mph | 97% | 07:01 / 16:19 |
| 2026-12-04 | Denver, CO | Fog | 32°F (feels 26°) | 52° / 31° | 2% | 7 mph | 90% | 07:04 / 16:35 |
| 2026-12-03 | Appleton, WI | Fog | 41°F (feels 37°) | 48° / 39° | 2% | 11 mph | 98% | 07:11 / 16:15 |
| 2026-12-03 | Chicago, IL | Overcast | 46°F (feels 41°) | 59° / 44° | 3% | 8 mph | 89% | 07:00 / 16:19 |
| 2026-12-03 | Denver, CO | Heavy snow | 35°F (feels 26°) | 44° / 32° | 93% | 15 mph | 100% | 07:04 / 16:35 |
| 2026-12-02 | Appleton, WI | Fog | 34°F (feels 29°) | 45° / 32° | 1% | 13 mph | 99% | 07:10 / 16:15 |
| 2026-12-02 | Chicago, IL | Overcast | 34°F (feels 27°) | 51° / 33° | 0% | 11 mph | 89% | 06:59 / 16:20 |
| 2026-12-02 | Denver, CO | Light rain | 31°F (feels 25°) | 55° / 29° | 24% | 9 mph | 63% | 07:03 / 16:35 |
| 2026-12-01 | Appleton, WI | Overcast | 32°F (feels 25°) | 41° / 27° | 7% | 11 mph | 90% | 07:09 / 16:16 |
| 2026-12-01 | Chicago, IL | Overcast | 31°F (feels 24°) | 40° / 31° | 1% | 9 mph | 85% | 06:58 / 16:20 |
| 2026-12-01 | Denver, CO | Overcast | 36°F (feels 27°) | 57° / 33° | 0% | 8 mph | 38% | 07:02 / 16:35 |
| 2026-11-30 | Appleton, WI | Overcast | 32°F (feels 25°) | 36° / 28° | 1% | 10 mph | 69% | 07:08 / 16:16 |
| 2026-11-30 | Chicago, IL | Overcast | 32°F (feels 25°) | 40° / 31° | 0% | 9 mph | 82% | 06:57 / 16:20 |
| 2026-11-30 | Denver, CO | Overcast | 28°F (feels 19°) | 61° / 26° | 0% | 11 mph | 56% | 07:01 / 16:36 |
