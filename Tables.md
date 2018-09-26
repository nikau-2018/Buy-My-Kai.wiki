## users

| Column     | Type    | Constraints |
| --------   | ------- | ----------- |
| id         | integer | PK          |
| name       | string  | UNIQUE      |
| email      | integer |             |
| hash       | string  |             |
| lat-long   | string  |             |
| address    | string  |             |
| product_id | string  |             |
| hours      | string  |             |

## product


| Column      | Type      | Constraints  |
| ----------  | --------- | ------------ |
| id          | integer   | PK           |
| name        | integer   | FK: users.id |
| price       | integer   | FK: foods.id |
| quantity    | integer   | FK: foods.id |
| description | integer   | FK: foods.id |
| category    | integer   | FK: foods.id |
| organic     | integer   | FK: foods.id |
| free-range  | timestamp |              |

