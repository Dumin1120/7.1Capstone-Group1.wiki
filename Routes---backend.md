# Backend Routes Table

| HTTP Method | Controller | Action | URL | Description |
| :---: | :---: | :---: |  --- |  --- |
| POST | eslint | CREATE | /eslint | send code to analyze |
| POST | eslint | CREATE | /eslint/fix | receive fixed code |
| GET | stats | SHOW | /stats?uid=abc | get all data of a user |
| POST | stats | CREATE | /stats/daily | get single day data of a user |
| POST | stats | CREATE | /stats/weekly | get single week data of a user |
| POST | stats | CREATE | /stats/annually | get single year data of a user |
| POST | stats | CREATE | /stats/annual-chart | get current year data of a user |
| DELETE | stats | DESTROY | /stats/:uid | delete all data of a user |
