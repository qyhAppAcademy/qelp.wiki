## ```users```
| Column Name           | Data Type | Details                   |
|-----------------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```email```           | string    | not null, indexed, unique |
| ```password_digest``` | string,   | not null                  |
| ```session_token```   | string    | not null, indexed, unique |
| ```first_name```      | string    | not null                  |
| ```last_name```       | string    | not null                  |
| ```created_at```      | datetime  | not null                  |
| ```updated_at```      | datetime  | not null                  |
- a ```user``` has many ```reviews```

## ```businesses```
| Column Name        | Data Type | Details               |
|--------------------|-----------|-----------------------|
| ```id```           | integer   | not null, primary key |
| ```name```         | string    | not null, indexed     |
| ```address```      | string    | not null, unique      |
| ```city```         | string    | not null              |
| ```state```        | string    | not null              |
| ```zip_code```     | string    | not null              |
| ```lat```          | decimal   | not null              |
| ```lng```          | decimal   | not null              |
| ```phone_number``` | string    | not null              |
| ```website```      | string    |                       |
| ```open```         | datetime  | not null              |
| ```close```        | datetime  | not null              |
| ```category```     | string    | not null              |
| ```price```        | string    | not null              |
| ```created_at```   | datetime  | not null              |
| ```updated_at```   | datetime  | not null              |
- a ```business``` has many ```reviews``` 

## reviews
| Column Name       | Date Type | Details                        |
|-------------------|-----------|--------------------------------|
| ```id```          | integer   | not null, primary key          |
| ```rating```      | integer   | not null                       |
| ```body```        | string    | not null                       |
| ```user_id```     | integer   | not null, indexed, foreign key |
| ```business_id``` | integer   | not null, indexed, foreign key |
| ```created_at```  | datetime  | not null                       |
| ```updated_at```  | datetime  | not null                       |
- a ```review``` belongs to one ```user``` 
- a ```review``` belongs to one ```business``` 