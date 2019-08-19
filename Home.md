Welcome to the niceday wiki!


# API List
- USER
  - [Register](#register)
  - [Login](#login)
  - [Verify](#verify)
  - [Logout](#logout)
  - [Check Token](#check-token)
  - [Renew Token](#renew-token)
  - [Get Profile](#get-profile)
  - [Update Profile](#update-profile)
  - [Checkin](#checkin)
- ASSET
  - [Add Credit Card](#add-credit-card)
  - [Remove Credit Card](#remove-credit-card)
  - [List Card](#list-card)
  - [List Given Card](#list-given-card)
  - [Read Card](#read-card)
  - [Give Card](#give-card)
  - [Take Card](#take-card)
  - [Return Card](#return-card)
- BUSINESS
  - [Daily Summary](#daily-summary)
  - [Monthly Summary](#monthly-summary)
  - [Business Growth](#business-growth)

## USER
### Register
Register new user with email.
```file
API: https://play.niceday.tw/register
METHOD: POST
HEADER:
  Content-Type: application/json

BODY:
  {
    "name": "Emily Liang"
    "email": "emilyliang@mermer.cc"
    "password": "[]sk><21__sa"
  }

SUCCESS:
  {
    "success": true,
    "data": {
      "UID": "bd5e5eb049f3907175f54f5a571ba6b9fdea36ab",
      "next": 1564828222214
    }
  }

ERROR: Unknown exception
  {
    "success": false,
    "code": "00000000",
    "message": "Unknown exception"
  }

ERROR: Invalid email 
  {
    "success": false,
    "code": "00000001",
    "message": "Invalid email"
  }

ERROR: Used Email
  {
    "success": false,
    "code": "00000002",
    "message": "Account already exist"
  }

ERROR: Try too many times
  {
    "success": false,
    "code": "00000002",
    "message": "Try too many times, please retry after 472 seconds"
  }
```

### Login
Login with email.
```file
API: https://play.niceday.tw/login
METHOD: POST
HEADER: 
  Content-Type: application/json

BODY:
  {
     "email": "emilyliang@mermer.cc"
     "password": "[]sk><21__sa"
  }

SUCCESS:
  {
    "success": true,
    "data": {
      "UID": "bd5e5eb049f3907175f54f5a571ba6b9fdea36ab",
      "next": 1564828222214
    }
  }

ERROR: Unknown exception
  {
    "success": false,
    "code": "00000000",
    "message": "Unknown exception"
  }

ERROR: Invalid email 
  {
    "success": false,
    "code": "00000001",
    "message": "Invalid email"
  }

ERROR: Try too many times
  {
    "success": false,
    "code": "00000002",
    "message": "Try too many times, please retry after 472 seconds"
  }
```

### Logout
Destroy access token
```file
API: https://play.niceday.tw/logout
METHOD: GET
HEADER:
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY: -
SUCCESS:
  {
    "success": true,
    "data": {}
  }

ERROR: Unknown exception
  {
    "success": false,
    "code": "00000000",
    "message": "Unknown exception"
  }
```

### Check Token
Check if an API token is valid
```file
API: https://play.niceday.tw/token/verify
METHOD: POST
HEADER:
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY: -
SUCCESS: 
  {
    "success": true,
    "data": {}
  }

ERROR: Unknown exception
  {
    "success": false,
    "code": "00000000",
    "message": "Unknown exception"
  }

ERROR: Invalid token
  {
    "success": false,
    "code": "00000004",
    "message": "Invalid token"
  }

ERROR: Token expired
  {
    "success": false,
    "code": "00000005",
    "message": "Token expired"
  }
```

### Renew Token
Renew Token with token and token secret
```file
API: https://play.niceday.tw/token/renew
METHOD: POST
HEADER:
  Content-Type: application/json
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY:
  {
    "secret": "a70fda6bf6605269"
  }

SUCCESS:
  {
    "success": true,
    "data": {
      "token": "7e240de74fb1ed08fa08d38063f6a6a91462a815",
      "secret": "5cb138284d431abd"
    }
  }

ERROR: Unknown exception
  {
    "success": false,
    "code": "00000000",
    "message": "Unknown exception"
  }

ERROR: Invalid token / secret
  {
    "success": false,
    "code": "00000006",
    "message": "Invalid token / secret"
  }
```

### Get Profile
Get user profile
```file
API: https://play.niceday.tw/user/profile
METHOD: GET
HEADER:
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY: -
SUCCESS:
  {
    "success": true,
    "data": {
      "UID": "bd5e5eb049f3907175f54f5a571ba6b9fdea36ab",
      "account": "emilyliang@mermer.cc",
      "orders": [],
      "amount": 0,
      "myEvents": [],
    }
  }

ERROR: Unknown exception
  {
    "success": false,
    "code": "00000000",
    "message": "Unknown exception"
  }

ERROR: Invalid token
  {
    "success": false,
    "code": "00000004",
    "message": "Invalid token, please login first"
  }

ERROR: Token expired
  {
    "success": false,
    "code": "00000005",
    "message": "Token expired, please renew token"
  }
```

### Update Profile
Update user profile
```file
API: https://play.niceday.tw/user/profile
METHOD: PUT
HEADER:
  Content-Type: application/json
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
SUCCESS:
  {
    "success": true,
    "data": {}
  }
ERROR: Unknown exception
  {
    "success": false,
    "code": "00000000",
    "message": "Unknown exception"
  }

ERROR: Invalid token
  {
    "success": false,
    "code": "00000004",
    "message": "Invalid token, please login first"
  }

ERROR: Token expired
  {
    "success": false,
    "code": "00000005",
    "message": "Token expired, please renew token"
  }
```

## ASSET
### Add Credit Card
Add a credit card to user account
```file
API: https://play.niceday.tw/user/credit
METHOD: POST
HEADER:
  Content-Type: application/json
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
SUCCESS:
  {
    "success": true,
    "data": {
      "CCID": "9f3907175f54f5a571ba6",
    }
  }
ERROR: Unknown exception
  {
    "success": false,
    "code": "00000000",
    "message": "Unknown exception"
  }

ERROR: Invalid token
  {
    "success": false,
    "code": "00000004",
    "message": "Invalid token, please login first"
  }

ERROR: Token expired
  {
    "success": false,
    "code": "00000005",
    "message": "Token expired, please renew token"
  }
```

### Remove Credit Card
Remove a credit card from user account
```file
API: https://play.niceday.tw/user/credit/:CCID
METHOD: DELETE
HEADER:
  Content-Type: application/json
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
SUCCESS:
  {
    "success": true,
    "data": {}
  }
ERROR: Unknown exception
  {
    "success": false,
    "code": "00000000",
    "message": "Unknown exception"
  }

ERROR: Invalid token
  {
    "success": false,
    "code": "00000004",
    "message": "Invalid token, please login first"
  }

ERROR: Token expired
  {
    "success": false,
    "code": "00000005",
    "message": "Token expired, please renew token"
  }
```

### List Events
List all events
```file
API: https://play.niceday.tw/
METHOD: GET
HEADER:
  Content-Type: application/json
BODY: -
SUCCESS:
  {
    "success": true,
    "data": [
      {
        "title": "Diving",
        "image": "",
        "location": "",
        "price": 1750,
        "description": ""
      }
    ]
  }

ERROR: Unknown exception
  {
    "success": false,
    "code": "00000000",
    "message": "Unknown exception"
  }

```

### Post New Event
Post New Event
```file
API: https://play.niceday.tw/
METHOD: POST
HEADER:
  Content-Type: application/json
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY: 
  {

    "data": [
      {
        "title": "Diving",
        "image": "",
        "location": "",
        "price": 1750,
        "description": "",
        "成團人數": 20,
      }
    ]
  }
SUCCESS:
  {
    "success": true,
    "data": [
      {
        "name": "ITEM",
        "image": "",
        "from": "",
        "used": false,
        "stamp": ""
      }
    ]
  }
ERROR: Unknown exception
  {
    "success": false,
    "code": "00000000",
    "message": "Unknown exception"
  }

ERROR: Invalid token
  {
    "success": false,
    "code": "00000004",
    "message": "Invalid token, please login first"
  }

ERROR: Token expired
  {
    "success": false,
    "code": "00000005",
    "message": "Token expired, please renew token"
  }
```




