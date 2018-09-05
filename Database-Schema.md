## Users
| Column Name  | Data type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| username | string | not null, indexed |
| email | string | not null, indexed, unique |
| password digest  | string  | not null |
| session_token | string | not null, indexed, unique |
|created_at	| datetime	| not null
|updated_at	| datetime	| not null

## Routes
| Column Name  | Data type | Details |
| ------------- | ------------- | ------------- |
id |	integer	| not null, primary key
Workout type |	string	| not null
Route name |	string	| not null, unique within scope of user id
Description |	string	|
Coordinates | 	array or other? |	not null
user id |	integer	| not null, foreign key
created_at |	datetime |	not null
updated_at |	datetime |	not null

## Workouts
| Column Name  | Data type | Details |
| ------------- | ------------- | ------------- |
id |	integer	| not null, primary key
Distance |	integer |	not null
Duration |	time |	not null
Elevation |	integer |	not null
Sport	|string	 | not null
Date 	| datetime |	not null
Title	| string |	not null
user id	| integer |	not null, foreign key
created_at |	datetime |	not null
updated_at |	datetime |	not null
