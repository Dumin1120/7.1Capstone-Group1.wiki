# Backend Routes Table

| HTTP Method | Controller | Action | URL | Description |
| :---: | :---: | :---: |  --- |  --- |
| POST | eslint | CREATE | /eslint | send code to analyze |
| POST | eslint | CREATE | /eslint/fix | receive fixed code |

| GET | Users | SHOW | /users/:id |
| PUT | Users | UPDATE | /users/:id |
| DELETE | Users | DESTROY | /users/:id |
