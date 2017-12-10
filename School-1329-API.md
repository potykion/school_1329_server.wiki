# About

School 1329 API used for temporary password generation, user registration, events creation and more.

**Base url:** https://school-1329.herokuapp.com

# Methods

## POST: /api/users/generate_password

Generate temporary password with given date and level.

**Parameters:**

- _expiration_date_ - password expiration date (in UTC)
- _level_ - password level (1 - student, 2 - teacher)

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
## POST: /api/users/validate_password

Validate temporary password by given value and level.

**Parameters:**
- _value_ - password value
- _level_ - password level (1 - student, 2 - teacher)

**Example request:**
```
curl -X POST \
  https://school-1329.herokuapp.com/api/users/validate_password \
  -F value=HGy2LdYN \
  -F level=1
```

**Example response:**
```
{
    "valid": true
}
```

## POST: /api/users/register

Validate password value and level, create user with username on success.

**Parameters:**
- _value_ - password value
- _level_ - password level (1 - student, 2 - teacher)
- _username_ - user name

**Example request:**
```
curl -X POST \
  https://school-1329.herokuapp.com/api/users/register \
  -F value=HGy2LdYN \
  -F level=1 \
  -F username=pocan
```

**Example response:**
```
{
    "username": "pocan",
    "level": 1
}
```

## POST: /api/users/generate_admin_password

Generate password for admin page for given teacher.

**Parameters:**

- _username_ - teacher user name

**Example request:**

```
curl -X POST \
  https://school-1329.herokuapp.com/api/users/generate_admin_password \
  -F username=ychitel
```

**Example response:**
```
{
    "password": "FxebNTEx"
}
```
