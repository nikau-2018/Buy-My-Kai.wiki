## users

| Column     | Type    | Constraints |
| --------   | ------- | ----------- |
| id         | integer | PK          |
| name       | string  |             |
| email      | string  | UNIQUE      |
| hash       | string  |             |
| lat        | integer |             |
| long       | integer |             |
| address    | string  |             |
| suburb     | string  |             |
| city       | string  |             |
| postcode   | integer |             |
| product_id | integer | FK          |


## products


| Column      | Type      | Constraints  |
| ----------  | --------- | ------------ |
| id          | integer   | PK           |
| name        | string    |              |
| price       | string    |              |
| quantity    | string    |              |
| description | string    |              |
| category    | string    |              |
| organic     | boolean   |              |
| freerange  | boolean    |              |
| hours       | string    |              |

