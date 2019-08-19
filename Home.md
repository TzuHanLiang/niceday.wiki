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
Register new user with mobile phone number, to complete the process you need to call Verify API
You can try to login and send SMS 1 time in 5 minutes, 3 times in a day.
```file
API: https://api.cafeca.cc/api/v1/register
METHOD: POST
HEADER:
  Content-Type: application/json

BODY:
  {
    "mcc": "+886"
    "mobile": "0987654321"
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

ERROR: Invalid mobile country code / mobile number
  {
    "success": false,
    "code": "00000001",
    "message": "Invalid mobile country code / mobile number"
  }

ERROR: Try too many times
  {
    "success": false,
    "code": "00000002",
    "message": "Try too many times, please retry after 472 seconds"
  }
```

### Login
Login with mobile phone number, to complete the process you need to call Verify API.  
You can try to login and send SMS 1 time in 5 minutes, 3 times in a day.
```file
API: https://api.cafeca.cc/api/v1/login
METHOD: POST
HEADER: 
  Content-Type: application/json

BODY:
  {
    "mcc": "+886",
    "mobile": "0987654321"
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

ERROR: Invalid mobile country code / mobile number
  {
    "success": false,
    "code": "00000001",
    "message": "Invalid mobile country code / mobile number"
  }

ERROR: Try too many times
  {
    "success": false,
    "code": "00000002",
    "message": "Try too many times, please retry after 472 seconds"
  }
```

### Verify
Enter the verification number in SMS message and get the access token
```file
API: https://api.cafeca.cc/api/v1/token/:UID/:code
METHOD: GET
HEADER: -
BODY: -
SUCCESS:
  {
    "success": true,
    "data": {
      "token": "bd5e5eb049f3907175f54f5a571ba6b9fdea36ab",
      "secret": "a70fda6bf6605269"
    }
  }

ERROR: Unknown exception
  {
    "success": false,
    "code": "00000000",
    "message": "Unknown exception"
  }

ERROR: Invalid code
  {
    "success": false,
    "code": "00000003",
    "message": "Invalid code"
  }
```

### Logout
Destroy access token
```file
API: https://api.cafeca.cc/api/v1/logout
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
API: https://api.cafeca.cc/api/v1/token/verify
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
API: https://api.cafeca.cc/api/v1/token/renew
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
API: https://api.cafeca.cc/api/v1/user/profile
METHOD: GET
HEADER:
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY: -
SUCCESS:
  {
    "success": true,
    "data": {
      "UID": "bd5e5eb049f3907175f54f5a571ba6b9fdea36ab",
      "mcc": "+886",
      "mobile": "0987654321"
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
API: https://api.cafeca.cc/api/v1/user/profile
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

### Checkin
User checkin and earn reward
```file
API: https://api.cafeca.cc/api/v1/user/checkin
METHOD: POST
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
API: https://api.cafeca.cc/api/v1/user/credit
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
API: https://api.cafeca.cc/api/v1/user/credit/:CCID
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

### List Card
List all cards own by current user
```file
API: https://api.cafeca.cc/api/v1/user/card
METHOD: GET
HEADER:
  Content-Type: application/json
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY: -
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

### List Given Card
List all cards given to you, they maybe taken, returned or pending
```file
API: https://api.cafeca.cc/api/v1/user/given
METHOD: GET
HEADER:
  Content-Type: application/json
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY: -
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

### Read Card
Get the information of a card
```file
API: https://api.cafeca.cc/api/v1/user/card/:CAID
METHOD: GET
HEADER:
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY: -
SUCCESS:
  {
    "success": true,
    "data": {
      "name": "ITEM",
      "image": "",
      "from": "",
      "used": false,
      "stamp": ""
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

### Find Service Counter
Get the service counters list of a card
```file
API: https://api.cafeca.cc/api/v1/user/card/:CAID/servicecounters
METHOD: GET
HEADER:
  Content-Type: application/json
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY: -
SUCCESS:
  {
    "success": true,
    "data": [
      {
        "DID":"bd5e5eb049f3907175f54f5a571ba6b9fdea36ab",
        "name": "Emily's iPhone",
        "image": "",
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

### Give Card
Give a card to another user, to complete the process another user need to call Receive Card or Return Card API
```file
API: https://api.cafeca.cc/api/v1/user/card/:CAID/give
METHOD: POST
HEADER:
  Content-Type: application/json
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY:
  {
    to: "bd5e5eb049f3907175f54f5a571ba6b9fdea36ab"  // UID
  }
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

ERROR: Unusable card
  {
    "success": false,
    "code": "00000007",
    "message": "Unusable card, you do not have this card"
  }
```

### Take Card
Take a card and write a receipt
```file
API: https://api.cafeca.cc/api/v1/user/card/:CAID/take
METHOD: POST
HEADER:
  Content-Type: application/json
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY:
  {
    "detail": "中杯:冰:無糖:少冰:加仙草"
  }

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

ERROR: Unusable card
  {
    "success": false,
    "code": "00000007",
    "message": "Unusable card, you do not have this card"
  }
```

### Return Card
Return a card if you do not want this
```file
API: https://api.cafeca.cc/api/v1/user/card/:CAID/return
METHOD: POST
HEADER:
  Content-Type: application/json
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
    "message": "Invalid token, please login first"
  }

ERROR: Token expired
  {
    "success": false,
    "code": "00000005",
    "message": "Token expired, please renew token"
  }

ERROR: Unusable card
  {
    "success": false,
    "code": "00000007",
    "message": "Unusable card, you do not have this card"
  }
```

## BUSINESS OPERATING
### Daily Summary
Get the business data of today
```file
API: https://api.cafeca.cc/api/v1/business/daily
METHOD: GET
HEADER:
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY: -
SUCCESS:
  {
    "success": true,
    "data": {
     "exchanges": 46,
      "amount": 7680,
    "details":[
        {
          "item": "Latte",
          "price": 160,
          "exchange": 46,
        }
      ],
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

### Monthly Summary
Get the business data of this month
```file
API: https://api.cafeca.cc/api/v1/business/monthly
METHOD: GET
HEADER:
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY: -
SUCCESS:
  {
    "success": true,
    "data": {
     "exchanges": 46,
      "amount": 7680,
    "details":[
        {
          "item": "Latte",
          "price": 160,
          "exchange": 46,
        }
      ],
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

### Business Growth
Get the business growth data
```file
API: https://api.cafeca.cc/api/v1/business/growth
METHOD: GET
HEADER:
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY: -
SUCCESS: {
  "success": true,
  "data": {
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