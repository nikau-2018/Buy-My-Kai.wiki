## Routes

(all preceded by /api/v1)

### POST /adduser

```js
{
  "email": "person@gmail.com",
  "password": "password"
}
```
### POST /addproduce

```js
{
  "email": "person@gmail.com",
  "password": "password"
}
```
### PUT /updateUser

```js
{
  "email": "person@gmail.com",
  "password": "password"
}
```
### PUT /updateUser

```js
{
  "email": "person@gmail.com",
  "password": "password"
}
```




### POST /auth/login

```js
{
  "username": "Foople",
  "password": "Worfle"
}
```

### GET auth/logout

### GET foods

### GET lunchboxes
### GET lunchboxes/:id

### POST lunchboxes

```js
{
  "userId": 12345
}
```

## PUT lunchboxes/:id

```js
{
  protein: 54321
}
```

or (to remove):

```js
{
  produce: null
}
```

## DELETE lunchboxes/:id