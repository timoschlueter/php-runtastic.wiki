# Runtastic Pro App Analysis
To get rid of the dirty DOM-Parsing in the current version of "php-runtastic" i started tinkering around the API calls send from the Runtastic Pro iOS App.

Here are some details for anyone interested.

## Login
To login to the Runtastic backend, you have to login first. It can be done by sending a uncompressed JSON string via POST request.

`URI: https://appws.runtastic.com/webapps/services/auth/login`

`Type: POST`

`Content-Type: JSON`

### POST-Data

`{
    "additionalAttributes": [
        "accessToken"
    ],
    "email": "user@example.com",
    "password": "thepassword"
}`

### Header
The mandatory Request-Header Attributes are:

(Note: Content-Length and X-Date have to be generated)

>Host:               appws.runtastic.com  
X-App-Key:          at.runtastic.runtastic.pro  
Content-Length:     56  
X-Auth-Token:       5b3e1c74b148d0229f4b2fb299eb952966f93c24  
X-Date:             2014.12.12 20:25:20  
Connection:         keep-alive  
X-App-Feature-Set:  pro  
Accept:             */*  
Content-Type:       application/json  
Accept-Encoding:    deflate  

### Response

The response is a uncompressed JSON string:

>
{  
    "userId": "13374711",  
    "accessToken": "238af7a6fsdg998sdg7s6asfas77f9sd4as4da433as56f7sdg77s7f65a7s7dsa",      
    "uidt": "89a9sdaaa9a6f67dg7s9sg987asd8hj9rq8a6s6c"    
}  


User-ID and Access-Token are needed to proceed with further calls to the backend.

## User data

After getting User-ID and Access-Token, its possible to receive all the user info for the logged-in user via a simple GET request.

`URI: https://appws.runtastic.com/webapps/services/users/13374711?access_token= 238af7a6fsdg998sdg7s6asfas77f9sd4as4da433as56f7sdg77s7f65a7s7dsa`

`Type: GET  `

### Header

The header attributes from the login are still valid while doing the GET request. As far as i noticed, changes in the header don't affect the connection as long as its the same session and the cookies are still stored.

### Response

>
{  
    "firstName": "Donald",  
    "lastName": "Duck",  
    "height": "1.86",  
    "weight": "84.0",  
    "gender": "M",  
    "birthday": "567043200000",  
    "countryCode": "DE",  
    "locale": "en",  
    "unit": "0",  
    "avatarUrl": "http://avatars0.runtastic.com/files/5234284/big.avatar_upload_ 13374711.JPG?updatedAt=1402413757000",  
    "weightUnit": "0",  
    "temperatureUnit": "0",  
    "liquidUnit": "0",  
    "agbAccepted": "true",  
    "localytics": "Gold-Paid.>12M",  
    "membershipStatus": "gold.paid",  
    "createdAt": "1305832375000",  
    "subscriptions": [  
        {  
            "id": "15698267",  
            "updatedAt": "1417224709000",  
            "status": "paid",  
            "planName": "gold",  
            "validFrom": "1417377307000",  
            "validTo": "1448913307000",  
            "paidContractSince": "1385841307000",  
            "active": "true",  
            "paymentProvider": "adyen",  
            "paymentProviderText": "Runtastic.com"  
        }  
    ],  
    "email": "user@example.com",  
    "isEmailConfirmed": "true"  
},  
"userSettings": {  
    "myFitnessPalConnected": "true"  
},  
"dataChanged": "true"  
}  


Test


