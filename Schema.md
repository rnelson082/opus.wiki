# Schema

Users 

|column name| data type | details |
|-----------|-----------|---------|
| id | integer | not null, indexed, unique |       
| username | string | not null, indexed, unique |
| session_token | string | not null|
| password_digest | string | not null | 
| email | string | not null, indexed, unique |