Database Schema

### Users
| Column Name   | Data Type     | Details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| username      | string     | not null, unique  |
| password_digest | string      | not null |
| image_url | string      |  not null |
| session_token | string      |  not null |