## users

| Column     | Type    | Constraints |
| --------   | ------- | ----------- |
| id         | integer | PK          |
| name       | string  |             |
| email      | string  | UNIQUE      |
| hash       | string  |             |
| lat        | float   |             |
| long       | float   |             |
| address    | string  |             |
| suburb     | string  |             |
| city       | string  |             |
| postcode   | integer |             |
| description| string  |             |
| hours      | string  |             |

## products


| Column      | Type      | Constraints  |
| ----------  | --------- | ------------ |
| id          | integer   | PK           |
| user_id     | integer   | FK           |
| name        | string    |              |
| price       | string    |              |
| quantity    | string    |              |
| description | string    |              |
| category    | string    |              |
| organic     | boolean   |              |
| freerange  | boolean    |              |

