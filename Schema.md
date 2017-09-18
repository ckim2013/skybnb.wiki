# Database Schema

## `users`
|   Column Name   | Datatype | Details           |
|:---------------:|:--------:|-------------------|
|        id       |  integer | primary key       |
|       name      |  string  | not null, indexed |
| password_digest |  string  | not null          |
|  session_token  |  string  | not null          |
|      email      |  string  | not null, indexed |
|    created_at   | datetime | not null          |
|    updated_at   | datetime | not null          |
|    image_url    |  string  |                   |
