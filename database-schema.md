* NEED DATABASE SCHEMA SCREEN SHOT *
# Users
| column name | data type |  details         |
|-------------|-----------|------------------|
| id          | integer   | not null, PK     |
| username    | string    | not null, unique |
| email       | string    | not null, unique |
| created_at  | datetime  | not null         |
| updated_at  | datetime  | not null         |

# Categories
| column name | data type |  details         |
|-------------|-----------|------------------|
| id          | integer   | not null, PK     |
| name        | string    | not null, unique |
| created_at  | datetime  | not null         |
| updated_at  | datetime  | not null         |

# Questions
| column name | data type |  details               |
|-------------|-----------|------------------------|
| id          | integer   | not null, PK           |
| title       | string    | not null               |
| question    | text      | not null               |
| userId      | integer   | not null, FK(User)     |
| categoryId  | integer   | not null, FK(Category) |
| created_at  | datetime  | not null               |
| updated_at  | datetime  | not null               |

# Answers
| column name | data type |  details               |
|-------------|-----------|------------------------|
| id          | integer   | not null, PK           |
| answer      | text      | not null               |
| userId      | integer   | not null, FK(User)     |
| questionId  | integer   | not null, FK(Question) |
| created_at  | datetime  | not null               |
| updated_at  | datetime  | not null               |

# Votes
| column name | data type |  details             |
|-------------|-----------|----------------------|
| id          | integer   | not null, PK         |
| vote        | boolean   | not null             |
| userId      | integer   | not null, FK(User)   |
| answerId    | integer   | not null, FK(Answer) |
| created_at  | datetime  | not null             |
| updated_at  | datetime  | not null             |