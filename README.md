# Telegram AI & Market Report Bots

Two production Telegram bots running on daily schedules (Tehran time):

## Cash Cash — Daily AI Trends Report
- Researches X (via a mirror reader, no login), Polymarket and YouTube daily
- Produces **one detailed Persian PDF** (Doran font embedded, images included): AI trends, praised GitHub repos, freelance job opportunities, proven money-making methods — plus a 3-headline summary message
- Also runs an **hourly opportunity hunt**: fresh paid gigs matching my skills are flagged instantly

## Gold & Silver Morning Report (07:00 Tehran)
- Iranian abshode price + Eyar share price analysis, global gold/silver correlation
- Daily buy / neutral / sell verdict with a suggested board price

## Tech
Python, Telegram Bot API, cron scheduling, fpdf2 (RTL Persian PDF generation), yt-dlp
> Tokens and chat IDs are kept out of this repo.
