*NEED DATABASE SCHEMA SCREEN SHOT*
# Users
| column name    | data type |  details         |
|----------------|-----------|------------------|
| id             | integer   | not null, PK     |
| username       | string    | not null, unique |
| email          | string    | not null, unique |
| hashedPassword | string    | not null         |
| createdAt      | datetime  | not null         |
| updatedAt      | datetime  | not null         |

# Categories
| column name | data type |  details         |
|-------------|-----------|------------------|
| id          | integer   | not null, PK     |
| name        | string    | not null, unique |
| createdAt   | datetime  | not null         |
| updatedAt   | datetime  | not null         |

# Questions
| column name | data type |  details               |
|-------------|-----------|------------------------|
| id          | integer   | not null, PK           |
| title       | string    | not null               |
| description | text      | not null               |
| userId      | integer   | not null, FK(User)     |
| categoryId  | integer   | not null, FK(Category) |
| createdAt   | datetime  | not null               |
| updatedAt   | datetime  | not null               |

# Answers
| column name | data type |  details               |
|-------------|-----------|------------------------|
| id          | integer   | not null, PK           |
| description | text      | not null               |
| userId      | integer   | not null, FK(User)     |
| questionId  | integer   | not null, FK(Question) |
| createdAt   | datetime  | not null               |
| updatedAt   | datetime  | not null               |

# Votes
| column name | data type |  details             |
|-------------|-----------|----------------------|
| id          | integer   | not null, PK         |
| value       | boolean   | not null             |
| userId      | integer   | not null, FK(User)   |
| answerId    | integer   | not null, FK(Answer) |
| createdAt   | datetime  | not null             |
| updatedAt   | datetime  | not null             |

![Diagram](http://prntscr.com/26dopry)