# Schema

Users 

|column name| data type | details |
|-----------|-----------|---------|
| id | integer | not null, indexed, unique |       
| username | string | not null, indexed, unique |
| session_token | string | not null|
| password_digest | string | not null | 
| email | string | not null, indexed, unique |
| is_teacher | boolean | not null |

Profile

|column name| data type | details |
|-----------|-----------|---------|
| id | integer | not null, indexed, unique |       
| name | string | not null, indexed, unique |
| email | string | not null |
| phone | string | not null |
| school | string | not null | 
| grade | integer | not null |
| payment_plan | string | not null |
| has_paid | boolean | not null |
| stats | hash | not null |
| schedule | hash | not null |

Users 

|column name| data type | details |
|-----------|-----------|---------|
| id | integer | not null, indexed, unique |       
| username | string | not null, indexed, unique |
| session_token | string | not null|
| password_digest | string | not null | 
| email | string | not null, indexed, unique |