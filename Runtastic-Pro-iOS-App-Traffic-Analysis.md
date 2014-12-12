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

´Host:               appws.runtastic.com
X-App-Key:          at.runtastic.runtastic.pro
Content-Length:     56
X-Auth-Token:       5b3e1c74b148d0229f4b2fb299eb952966f93c24
X-Date:             2014.12.12 20:25:20
Connection:         keep-alive
X-App-Feature-Set:  pro
Accept:             */*
Content-Type:       application/json
Accept-Encoding:    deflate´
