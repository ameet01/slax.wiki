### Users
| Column Name   | Data Type     | Details  |
| :------------- |:-------------| :-----|
| id      | integer | not null, primary key |
| username      | string     | not null, unique, indexed  |
| password_digest | string      | not null |
| image_url | string      |  not null |
| session_token | string      |  not null, indexed |
| created_at | datetime      |  not null |
| updated_at | datetime      |  not null |

* `has_many :messages`
* `has_many :channels`
    *    `through :subscriptions`

### Channels
| Column Name   | Data Type     | Details  |
| :------------- |:-------------| :-----|
| id      | integer | not null, primary key |
| name      | string     | not null, unique  |
| description | string      | not null |
| image_url | string      |  not null |
| is_dm | boolean      |  inclusion: [true, false] |
| created_at | datetime      |  not null |
| updated_at | datetime      |  not null |

* `has_many :messages`
* `has_many :users`
    *   `through :subscriptions`

### Messages
| Column Name   | Data Type     | Details  |
| :------------- |:-------------| :-----|
| id      | integer | not null, primary key |
| body      | string     | not null   |
| user_id | integer      | not null, foreign key, indexed |
| channel_id | integer      |  not null, foreign key, indexed |
| [user_id, channel_id] | integer      | indexed together |
| created_at | datetime      |  not null |
| updated_at | datetime      |  not null |

* `belongs_to :user`
* `belongs_to :channel`

### Channel Subscriptions
| Column Name   | Data Type     | Details  |
| :------------- |:-------------| :-----|
| id      | integer | not null, primary key |
| user_id | integer      | not null, foreign key, indexed |
| channel_id | integer      |  not null, foreign key, indexed |
| [user_id, channel_id] | integer      |  unique, indexed together |
| created_at | datetime      |  not null |
| updated_at | datetime      |  not null |

* `belongs_to :user`
* `belongs_to :channel`