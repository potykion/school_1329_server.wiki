# Info

Methods for passwords generation and user creation.

# Methods

## /api/users/generate_password

Generate temporary password with given date and level.

### Request fields

Name | Description
--- | ---
**expiration_date** | password expiration date (in UTC)
**level** | password level (1 - student, 2 - teacher)

### Response fields

Name | Description
--- | ---
**expiration_date** | password expiration date (in UTC)
**password_value** | password value
**level** | password level (1 - student, 2 - teacher)

### Example request

```
curl -X POST \
  https://school-1329.herokuapp.com/api/users/generate_password \
  -F expiration_date=2017-12-18T12:00:00 \
  -F level=1
```

### Example response 
```
{
    "expiration_date": "2017-12-18T12:00:00Z",
    "password_value": "HGy2LdYN",
    "level": 1
}
```
## /api/users/validate_password

Validate temporary password by given value and level.

### Request fields

Name | Description
--- | ---
**level** | password level (1 - student, 2 - teacher)
**password_value** | password value

### Response fields

Name | Description
--- | ---
**valid** | true if password is valid, false otherwise

### Example request
```
curl -X POST \
  https://school-1329.herokuapp.com/api/users/validate_password \
  -F password_value=HGy2LdYN \
  -F level=1
```

### Example response
```
{
    "valid": true
}
```

## /api/users/register

Validate password value and level, create user with username on success.

### Request fields

Name | Description
--- | ---
**password_value** | password value
**level** | user level (1 - student, 2 - teacher)
**username** | user name

### Response fields 

Name | Description
--- | ---
**username** | user name
**level** | user level (1 - student, 2 - teacher) 

### Example request
```
curl -X POST \
  https://school-1329.herokuapp.com/api/users/register \
  -F password_value=HGy2LdYN \
  -F level=1 \
  -F username=pocan
```

### Example response
```
{
    "username": "pocan",
    "level": 1
}
```


## /api/users/generate_admin_password

Generate password for admin page for given teacher.


### Request fields

Name | Description
--- | ---
**username** | user name

### Response fields 

Name | Description
--- | ---
**password_value** | generated password

### Example request

```
curl -X POST \
  https://school-1329.herokuapp.com/api/users/generate_admin_password \
  -F username=ychitel
```

### Example response
```
{
    "password_value": "FxebNTEx"
}
```
