## ```users```
| Column Name           | Data Type | Details                   |
|-----------------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```session_token```   | string    | not null, indexed, unique |
| ```email```           | string    | not null, indexed, unique |
| ```password_digest``` | string,   | not null                  |
| ```first_name```      | string    | not null                  |
| ```last_name```       | string    | not null                  |
| ```created_at```      | datetime  | not null                  |
| ```updated_at```      | datetime  | not null                  |

+ index on ```session_token, unique: true```
+ index on ```email, unique: true```
+ ```has_many :reviews```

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
| ```open```         | datetime  | not null              |
| ```close```        | datetime  | not null              |
| ```category```     | string    | not null              |
| ```price```        | string    | not null              |
| ```phone_number``` | string    | not null              |
| ```website```      | string    |                       |
| ```created_at```   | datetime  | not null              |
| ```updated_at```   | datetime  | not null              |

+ index on ```name```
+ ```has_many :reviews```
+ ```has_many :images, :as => :imageable```

## ```reviews```
| Column Name       | Date Type | Details                        |
|-------------------|-----------|--------------------------------|
| ```id```          | integer   | not null, primary key          |
| ```business_id``` | integer   | not null, indexed, foreign key |
| ```user_id```     | integer   | not null, indexed, foreign key |
| ```rating```      | integer   | not null                       |
| ```body```        | string    | not null                       |
| ```created_at```  | datetime  | not null                       |
| ```updated_at```  | datetime  | not null                       |

+ ```business_id``` references ```businesses```
+ ```user_id``` references ```users```
+ index on ```[:business_id, :user_id], unique: true```
+ ```belongs_to :business```
+ ```belongs_to :user```
+ ```has_many :images, :as => :imageable```

## ```images```
| Column Name          | Date Type | Details               |
|----------------------|-----------|-----------------------|
| ```id```             | integer   | not null, primary key |
| ```imageable_id```   | integer   | not null, foreign key |
| ```imageable_type``` | string    | not null              |
| ```url```            | string    | not null              |
| ```created_at```     | datetime  | not null              |
| ```updated_at```     | datetime  | not null              |

+ ```imageable_id``` references ```imageable```
+ ```belongs_to :imageable, :polymorphic => true```