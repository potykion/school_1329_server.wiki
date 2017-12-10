Welcome to the School 1329 API!

## POST: /api/users/generate_password

**Parameters:**

- _expiration_date_ - expiration date of password in UTC
- _level_ - level of password (1 - student, 2 - teacher)

**Example request:**

```
curl -X POST \
  https://school-1329.herokuapp.com/api/users/generate_password \
  -F expiration_date=2017-12-18T12:00:00 \
  -F level=1
```

**Example response:**
```
{
    "expiration_date": "2017-12-18T12:00:00Z",
    "value": "HGy2LdYN",
    "level": 1
}
```