# **Database Schema**

![Screenshot 2023-10-03 at 2 26 36 PM](https://github.com/Maria-R01/Not-IKEA/assets/114263285/7f6832a3-152e-4a9b-a7bf-a02e8ab04fea)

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
