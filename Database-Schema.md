# **Database Schema**

![Screenshot 2023-10-03 at 8 57 28 AM](https://github.com/Maria-R01/Ikea-Clone/assets/114263285/65b63f16-4714-4ecf-98d3-67bbd1ed40b3)

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| firstNam    | string    | not null                  |
| lastName    | string    | not null                  |
| username    | string    | not null, unique          |
| email       | string    | not null, unique          |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
 
## `items`

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| id                | integer   | not null, primary key |
| itemName          | string    | not null              |
| price             | string    | not null              |
| availableQuantity | integer   | not null              |
| description       | text      | not null              |
| created_at        | datetime  | not null              |
| updated_at        | datetime  | not null              |

## `shoppingCart`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key | 
| userId        | integer   | not null, foreign key |
| itemId        | integer   | not null, foreign key |
| quantity      | integer   | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `userId` references `users` table
* `itemId` references `items` table

## `reviews`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| review        | integer   | not null                       | 
| stars         | integer   | not null                       |
| userId        | integer   | not null, foreign key          |
| itemId        | integer   | not null, foreign key          |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |


* `userId` references `users` table
* `itemId` references `items` table


## `images`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key | 
| itemId        | integer   | not null, foreign key |
| url           | string    | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `itemId` references `items` table
