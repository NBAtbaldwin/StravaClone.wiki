# Database Schema
## `Users`
| Column Name  | Data type | Details |
| ------------- | ------------- | ------------- |
| `id`  | integer  | not null, primary key |
| `username` | string | not null, indexed |
| `email` | string | not null, indexed, unique |
| `password_digest`  | string  | not null |
| `session_token` | string | not null, indexed, unique |
|`created_at`	| datetime	| not null
|`updated_at`	| datetime	| not null

`has_many :routes, :activities, :images`

## `Routes`
| Column Name  | Data type | Details |
| ------------- | ------------- | ------------- |
`id` |	integer	| not null, primary key
`activity_type` |	string	| not null
`route_name` |	string	| not null, unique within scope of user id
`description` |	string	|
`coordinates` | 	string (polyline) |	not null
`user_id` |	integer	| not null, foreign key
`created_at` |	datetime |	not null
`updated_at` |	datetime |	not null

`belongs_to :user`

## `Activities`
| Column Name  | Data type | Details |
| ------------- | ------------- | ------------- |
`id` |	integer	| not null, primary key
`distance` |	integer |	not null
`duration` |	time |	not null
`elevation` |	integer |	not null
`sport`	|string	 | not null
`date` 	| datetime |	not null
`title`	| string |	not null
`user_id`	| integer |	not null, foreign key
`created_at` |	datetime |	not null
`updated_at` |	datetime |	not null

`belongs_to :user`

## `Images`
| Column Name  | Data type | Details |
| ------------- | ------------- | ------------- |
`id` |	integer	| not null, primary key
`imageUrl` |	string |	not null
`user_id` |	integer |	not null, foreign key

`belongs_to :user`
