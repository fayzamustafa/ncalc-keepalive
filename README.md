# ncalc-keepalive

Scheduled keep-alive pings for the ncalc Telegram bot (https://t.me/Medicalculbot), which runs on a Render free instance that sleeps after 15 minutes idle.

The workflow pings the service every 5 minutes between 07:00 and 23:00 Cairo. It never fails the run: a cold instance answers with a large wake page or a 502, and that still counts as a wake.

Cairo is UTC+2 in winter and UTC+3 from 24 April to 29 October, so the cron is adjusted at each clock change.
