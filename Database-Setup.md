# PSQL Database Schema

1. Users

| Name | Datatype | Constraints |
| :---: | :---: | :---: |
| email | VARCHAR(100) | unique |
| pw_hash | TEXT | not null |
| name | VARCHAR(100)| not null |

2. Reviews

| Name | Datatype | Constraints |
| :---: | :---: | :---: |
| item_num | STRING | unique |
| rating | INT | 1 ~ 5 |
| email | VARCHAR(100) | unique |
