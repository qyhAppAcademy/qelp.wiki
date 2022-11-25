## ```users```
| Column Name           | Data Type | Details                   |
|-----------------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```first_name```      | string    | not null                  |
| ```last_name```       | string    | not null                  |
| ```email```           | string    | not null, indexed, unique |
| ```session_token```   | string    | not null, indexed, unique |
| ```password_digest``` | string,   | not null                  |
| ```created_at```      | datetime  | not null                  |
| ```updated_at```      | datetime  | not null                  |
- a ```user``` has many ```reviews```