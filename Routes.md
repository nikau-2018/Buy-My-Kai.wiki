## Routes

(all preceded by /api/v1)

### POST /adduser

```js
{
  "name": "Person",
  "email": "person@gmail.com"
  "hash": "password"
}
```

### POST /addproduce

```js
{
  "name": "Apple",
  "price": "$4"
  "image": "image.jpg"
  "address": "5 Happy Lane"
  "suburb": "Parnell"
  "city": "Auckland"
  "postcode": "0622"
  "quantity": "12",
  "description": "Picked last week, good for another week",
  "category": "fruit",
  "organic": "true",
  "free-range": "false"
}
```


### PUT /updateUser

```js
{
  "name": "Frank Food",
  "email": "person@gmail.com"
}
```

### PUT /updateProduce

```js
{
  "name": "Apple",
  "price": "$4"
  "image": "image.jpg"
  "address": "5 Happy Lane"
  "suburb": "Parnell"
  "city": "Auckland"
  "postcode": "0622"
  "quantity": "12",
  "description": "Picked last week, good for another week",
  "category": "fruit",
  "organic": "true",
  "free-range": "false"
}
```

### DEL /deleteProduce

### DEL /deleteUser

### GET /getProduce

### GET /getUser

### GET /getSellers
