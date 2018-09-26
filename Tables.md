## users

| Column     | Type    | Constraints |
| --------   | ------- | ----------- |
| id         | integer | PK          |
| name       | string  |             |
| email      | integer | UNIQUE      |
| hash       | string  |             |
| lat-long   | string  |             |
| address    | string  |             |
| product_id | string  | FK          |
| hours      | string  |             |

## product


| Column      | Type      | Constraints  |
| ----------  | --------- | ------------ |
| id          | integer   | PK           |
| name        | integer   |              |
| price       | integer   |              |
| quantity    | integer   |              |
| description | integer   |              |
| category    | integer   |              |
| organic     | integer   |              |
| free-range  | integer   |              |

