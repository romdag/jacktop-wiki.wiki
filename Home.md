# General interaction layout

- Iframe-client of the game sends requests to the TvBet game server.
- The JackTop server interacts with API partner for conducting money transactions and other actions.

# Iframe integration
To integrate the game client into the iframe at the partner site, you need to use the following script:
```
https://<jacktopframe>/assets/jacktop-frame.js
```
## Frame.js
https://<jacktopframe>/assets/jacktop-frame.js

```js
new JackTopFrame({
  'lng'        : 'en',
  'clientId'   : '35',
  'tokenAuth'  : '<token>',
  'server'     : 'https://<jacktopframe>',
  'floatTop'   : '#fTop',
  'containerId': 'jacktop-game',
  'game_id'   : 100302
});
```
## Parameters and default values

```js
var params = {
    'lng'               : 'en',  // language, English by default
    'tokenAuth'         : false, // token authorization
    'clientId'          : false, // client id
    'server'            : false, // url of TvBet server
    'containerId'       : 'JackTopGame', // id of the container element which will be inserted in the iframe
    'singleGame'        : false, // disables the menu and launches a specific game by id
    'gameType'          : false, // starts a specific game by id (it takes priority over the singleGame)
    'roomId'            : false, // starts a specific room by id (it takes priority over the singleGame)
    'page'              : false, // when you start go to the page
    'noSoon'            : false, // disable games marked “Soon”
    'floatTop'          : false, // floating element selector (if the site has a floating menu)
    'pinned'            : false, // open game in pinned mode
    'exitUrl'           : false, // the URL for exiting the game, it is only displayed in the mobile version (it takes priority over the same setting in the admin panel)
    'gameAuth'          : null,  // URL or global js function. If set, when an unauthorized user tries to click "Place a Bet", he will be redirected to the specified address, or the specified function will be called.'
    'game_id'           : false, // can be used to encode gameType and roomId
    'messageOrigin'.    : false, // partner emulator URL  
    'scrollContainer'   : false, // Если вы используете «overflow: scroll» для какого-либо элемента над iframe, вам нужно установить селектор css этого элемента в параметр «scrollContainer», иначе установите его «false»
}
```

## An example code for integration using the bootloader

```js
<script type="text/javascript" src="https://<jacktopframe>/assets/jacktop-frame.js"></script>
<script>
  (function () {
    new JackTopFrame({
      'lng'        : 'en',
      'clientId'   : '9999',
      'tokenAuth'  : '8fgi340g3oif039efj3jef039ejfoerjg',
      'server'     : 'https://it-gateway.eu',
      'floatTop'   : '#fTop',
      'containerId': 'jacktop-game',
      'game_id'   : 100302
    }).mount();
  })();
</script>
```

If for some reason the jacktopframe loader code is not suitable for your page, you can connect the jframe by the link and register all the necessary event handlers via javascript.

# The tokens system

On the partner server generate an alphanumeric string, it's called a token. Each user must correspond to 2 tokens. The first is the authentication token, which is substituted into the iframe address as the tokenAuth parameter.
It is used to request authentication, get user data and get 2nd token. The second is the interaction token, which is used for other operations.

Tokens must satisfy the following requirements:

1. Contain letters and numbers.
1. Be 10 to 100 symbols long.
1. Be unique to each user.
1. Have a limited timeline (60 minutes).

We recommend you update the lifetime of the token if API request is successful.

# Security check

All requests and responses between TvBet and partner servers must contain the time of formation (ti) and signature (si). JSON is the format used for requests and responses.

## Parameter “ti” (time)

It is equal to the number of seconds when the request or response was made, since UNIX Epoch.

```
For all queries which were described below the “ti” parameter is the number of seconds which begins from Unix Epoch (January 1 1970 00:00:00 GMT)
```

An example of getting current time:

**PHP**
```php
time();
```

**C#**
```cs
(DateTime.UtcNow.Subtract(new DateTime(1970, 1, 1))).TotalSeconds;
//or
DateTimeOffset.UtcNow.ToUnixTimeSeconds();
```

If the difference between the value of the “ti” parameter that came in the request from TvBet to the partner server exceeds the current time value by 3 seconds it means the data is considered irrelevant and an error response should be returned.

If the difference between the value of the “ti” parameter, which came in the response from the partner server to TvBet, exceeds the current time value by 3 seconds it means the data is not considered relevant and an error will be displayed.

### An example of a query with “ti” parameter
```json
{
    "ti": 1516176813,
    "si": "IS1cJRqj1FryTWWDhFpFVw==",
    "to": "ab9984617a6ec835844bacbd47bfb59c"
}
```
### An example of a response with an error
```json
{
    "ti": 1516176823,
    "si": "h1d/EC2o+jqa45p+tAnYIA==",
    "sc": false,
    "cd": 2,
    "er": "The request time exceeds 3 seconds",
    "val": null
}
```

**This is done so that the bets of test accounts do not fall into the general statistics ts = true. For real accounts ts = false.**

## Parameter “si” (signature)

The signature is the base64 MD5 converted hash of the concatenation of the request and the private key.

**Each partner has their own private key.**

Let's consider step-by-step the creation of "si" signature. As an example we can use the following query:
```json
{
    "ti": 1520430024,
    "to": "c41d77361ffe32b0fdaf04d59377d436",
    "bid": 228784,
    "tt": 1,
    "sm": "2.3"
}
```
1. We should convert the query into a JSON string (obviously, the order of parameters in the query is important and it must match this example).
```json
{"ti":1520430024,"to":"c41d77361ffe32b0fdaf04d59377d436","bid":228784,"tt":1,"sm":"2.3"}
```
2. Then we must concatenate the JSON string received and the private key.
```
{"ti":1520430024,"to":"c41d77361ffe32b0fdaf04d59377d436","bid":228784,"tt":1,"sm":"2.3"}faas3c1e3a3c8ae56r8g845e0ba2tb3ccv
```
3. We calculate MD5 hash of the received string.
```
402a171664ee5d37823c5c98a23c6a56
```
4. We must convert hash (bytes, not a string) in base64 string. 
```
QCoXFmTuXTeCPFyYojxqVg==
```

### Example of the code that forms the signature (Php)
```php
$md5_hex_string = md5($json_string . $secret_key);
$sign = base64_encode(hex2bin($md5_hex_string));
```
### Example of the code that forms the signature (C#)
```cs
var stringBytes = Encoding.UTF8.GetBytes(jsonString + secretKey);
using (MD5 md5Hash = MD5.Create())
{
    var md5BytesArray = md5Hash.ComputeHash(stringBytes);
    var sign = Convert.ToBase64String(md5BytesArray);
}
```

5. Form the request with the received signature.
```json
{
    "ti": 1520430024,
    "si": "QCoXFmTuXTeCPFyYojxqVg=="
    "to": "c41d77361ffe32b0fdaf04d59377d436",
    "bid": 228784,
    "tt": 1,
    "sm": "2.3"
}
```

It is obvious that the verification of this request is carried out in the same way with previously deleted "si" paramerter.

### An example of response with an error
```json
{
    "ti": 1520430028,
    "si": "efNxQarWtkW21sqn4/7o5g==",
    "sc": false,
    "cd": 5,
    "er": "The signature of request is wrong",
    "val": null
}
```

# API of a partner

The TvBet server communicates with the API of a partner through HttpWebRequest which calls the methods described below. These methods should be implemented by the partner. The methods must be available from the following url pattern:

```
https://partners_api_url/method_name
```

## GetUserData
Authentication and getting user data.

```
POST https://partners_api_url/GetUserData
```

**A query example**
```json
{
    "ti": 1516176813,
    "si": "IS1cJRqj1FVyTWWDhFpFVw==",
    "to": "ab9984617a6ec835844bacbd47bfb59c",
    "ed": 102
}
```
- **ti** - request time (**uint64**)
- **si** - request signature (**string**)
- **to** - authentication token (**string**)
- **ed** - additional data (**optional**, can be used if you need to send additional information from the TvBet server) (**object**)

**A response example

```json
{
    "ti": 1516176823,
    "si": "H5CNHpawgp5ET2mpYtpRBg==",
    "sc": true,
    "cd": 0,
    "er": "",
    "val": {
        "uid": "29578409",
        "cc": "EUR",
        "to": "4c3b69185558977ce3e2bf1fae29b015",
        "ts": false,
        "bl": "4059.85"
    }
}
```

- **ti** - response time (**int64**)
- **si** - response signature (**string**)
- **sc** - the success of the operation (**bool**)
- **cd** - result code of the operation (**uint**)
- **er** - error message (string)
- **val** - response data:
  - **uid** - id of the partner’s user (**string**)
  - **cc** - currency code (**string**)
  - **to** - interaction token (token2) (**string**)
  - **ts** - user test (**bool**)
  - **bl** - user balance (**string**)

```

The parameter ts is stored on the server TvBet at the time of the first bet and in the future, requests with a different parameter value are considered to be erroneous. The user must have an unchanged test sign!
```

```
The maximum length of the partner's user id uid is 255 characters
```

```
There is a currency code manual in the supplement.
```

**An example of response with an error**

```json
{
    "ti": 1516176823,
    "si": "RzG/dB0CGNsLXSQgSjfsGw==",
    "sc": false,
    "cd": 5,
    "er": "The token not valid or no longer valid",
    "val": null
}
```

**Error codes “cd”:**
- 1 - Signature of request is invalid
- 2 - Request timeout exceeded
- 3 - User not found
- 4 - An interaction token not found
- 5 - Token not valid
- 6 - Token obsolete
- 28 - This game is unavailable due to an active bonus. More information can be found in My Account.
- 1000 - System error API

## RefreshToken
Extension of the life of the token or getting a new one.

```
POST https://partners_api_url/RefreshToken
```

**A query example**

```json
{
    "ti": 1516176813,
    "si": "IS1cJRqj1FVyTWWDhFpFVw==",
    "to": "ab9984617a6ec835844bacbd47bfb59c",
    "ed": 102
}
```

- **ti** - request time (**uint64**)
- **si** - request signature (**string**)
- **to** - authentication token (token1) (**string**)
- **ed** - additional data (**optional**, can be used if you need to send additional information from the TvBet server) (**object**)

**A response example**
```json
{
    "ti": 1516176823,
    "si": "H5CNHpawgp5ET2mpYtpRBg==",
    "sc": true,
    "cd": 0,
    "er": "",
    "val": {
        "to": "ab9984617a6ec835844bacbd47bfb59c"
    }
}
```

- **ti** - response time (**int64**)
- **si** - response signature (**string**)
- **sc** - success of the operation (**bool**)
- **cd** - result code of the operation (**uint**)
- **er** - error message (**string**)
- **val** - response data:
  - **to** - authentication token (token1) (**string**)

```
If the lifetime of the token has not expired, that is transferred in the request, then you need to update its lifetime and return it in the reply. If the token is outdated, then new tokens should be generated for the user, and in the response, return the authentication token.
```

**Error codes "cd":**
- 1 - Signature of request is invalid
- 2 - Request timeout exceeded
- 5 - Token not valid
- 1000 - System error API

## MakePayment

Execution of payment transactions.

```
POST https://partners_api_url/MakePayment
```

**An example of request**
```json
{
    "ti": 1516177630,
    "si": "nwCzFGY0OVDpp1wwxE3E/Q==",
    "to": "4c3b69185558977ce3e2bf1fae29b015",
    "bid": 228784,
    "tt": -1,
    "sm": "20"
}
```

- **ti** - time of the request **(uint64)**
- **si** - request signature **(string)**
- **to** - interaction token **(string)**
- **bid** - bet-id in TvBet **(uint64)**
- **tt** - transaction type **(int)**
- **sm** - sum with a dot separator (in account currency) **(string)**
- **tax** - tax amount with a dot separator (**optional**, in account currency) **(string)**
- **pr** - promo code **(optional)** **(string)**
- ed - additional data (**optional**, can be used if additional information is needed from the TvBet server) **(object)**

**"tt" transaction types:**
- -1 - betting
- 1 - payment (**sm=0 means lose**)
- 2 - refund rate
- -2 - cancel pay
- 4 - payout of the jackpot

**An example of response**
```json
{
    "ti": 1516177634,
    "si": "ZFtAaMH3TeuVdIvF3D5VQA==",
    "sc": true,
    "cd": 0,
    "er": "",
    "val": {
        "tid": "147035",
        "dt": 1515749778,
    }
}
```
- **ti** - response time (**int64**)
- **si** - signature of the response (**string**)
- **sc** - the success of the operation (**bool**)
- **cd** - the operation execution code (**uint**)
- **er** - error message (**string**)
- **val** - answer data:
  - **tid** - the partner transaction id (**string**)
  - **dt** - transaction time (**uint64**)

**An example of a response with an error**

```json
{
    "ti": 1516177634,
    "si": "nvUm3kpTe13YBQsmQQHvug==",
    "sc": false,
    "cd": 8,
    "er": "There are not enough funds on the user's balance",
    "val": null
}
```

**Error codes "cd":**
- 1 - Signature of request is invalid
- 2 - Request timeout exceeded
- 3 - User not found
- 4 - An interaction token not found
- 5 - Token not valid
- 6 - Token obsolete
- 7 - The amount is not correct
- 8 - Insufficient funds to make a bet. Please, make a deposit
- 9 - Adding transaction error
- 10 - Rate transaction not found
- 11 - User is locked
- 12 - Transaction already exists
- 13 - The user does not comply with the transaction
- 16 - The bet has already been canceled.
- 17 - Invalid type of transaction
- 18 - Request data error
- 19 - Promo code has already been used
- 20 - The promotion code is not found
- 21 - Insufficient user registration data to use promo code
- 22 - Free bet promo code is over
- 23 - User is not allowed to use promo code data
- 24 - The player’s bets limit has been reached
- 26 - Maximum odds exceeded
- 27 - The User’s wallet is busy
- 1000 - API system error

In case of an error "Transaction already exists" (code 12) in the response field "val" it is necessary to transfer the id of that transaction

```json
{
    "ti": 1516177634,
    "si": "nvUm3kpTe13YBQsmQQHvug==",
    "sc": false,
    "cd": 12,
    "er": "Transaction already exists",
    "val": {
        "tid": "147035"
    }
}
```

## GetPaymentInfo

Getting information about the payment transaction.

```
POST https://partners_api_url/GetPaymentInfo
```

**A query example**
```json
{
    "ti": 1516181924,
    "si": "DkahadATh0b3VlP96GAQyA==",
    "tid": "147121",
    "to": "4c3b69185558977ce3e2bf1fae29b015"
}
```
- **ti** - query time (**uint64**)
- **si** - digital request signature (**string**)
- **tid** - partner transaction id (**string**)
- **to** - interaction token (**string**)

**A response exаmple**

```json
{
    "ti": 1516181928,
    "si": "SQfMJ+sLo89DSBy45UCkVA==",
    "sc": true,
    "cd": 0,
    "er": "",
    "val": {
        "dt": 1520499223,
        "bid": 228987,
        "tt": -1,
        "uid": "29579409",
        "sm": "11"
    }
}
```
- **ti** - response time (**int64**)
- **si** - response signature (**string**)
- **sc** - operation success (**bool**)
- **cd** - operation execution code (**uint**)
- **er** - error message (**string**)
- **val** - data response:
  - **dt** - transaction time (**uint64**)
  - **bid** - id rates (**uint64**)
  - **tt** - type of transaction (**int**)
  - **uid** - user id of the partner (**string**)
  - **sm** - transaction sum (in account currency) (**string**)*
  - **tax** - tax amount with a dot separator (**optional**, in account currency) (**string**)

**An error response example**
```json
{
    "ti": 1516181928,
    "si": "G48jxamvRvNJQLV+Gyn1Yg==",
    "sc": false,
    "cd": 14,
    "er": "Transaction not found",
    "val": null
}
```

**Error codes "cd":**
- 1 - Request signature is invalid
- 2 - Request timeout exceeded
- 3 - User not found
- 4 - Interaction token not found
- 5 - Token not valid
- 6 - Token obsolete
- 14 - Transaction not found
- 18 - Request data error
- 1000 - API system error

## GetPromoInfo

Obtaining coupon characteristics to activate a promo code when accepting a bet on it.

```
Work general scheme is that partner on his side generates and distributes promotional codes to users. On the product page, during formation of the coupon, user can specify promotional code which he got. The coupon will be checked for compliance with the conditions set by the partner while accepting the bet **GetPromoInfo**. According to the results of the test will be generated the response and sent to the **pr** field of the **MakePayment** method.
```

```
POST https://partners_api_url/GetPromoInfo
```

**Request example**
```json
{
    "ti": 1516181924,
    "si": "DkahadATh0b3VlP96GAQyA==",
    "pr": "qwerty123",
    "to": "4c3b69185558977ce3e2bf1fae29b015"
}
```

- **ti** - request time (**uint64**)
- **si** - digital signature of the request (**string**)
- **pr** - promo code (**string**) may contain up to 10 characters of text, without restrictions on the special characters
- **to** - interaction token (**string**)

**A response exаmple**
```json
{
    "ti": 1516181928,
    "si": "SQfMJ+sLo89DSBy45UCkVA==",
    "sc": true,
    "cd": 0,
    "er": "",
    "val": {
        "am": "700",
        "mc": "3.5",
        "gts": [2,3],
        "bt": 1,
        "ec": 2,
        "gtl": [
            {
                "gt": 2,
                "c": 3
            },
            {
                "gt": 3,
                "c": 3
            }
        ]
    }
}
```

- **ti** - response time (**int64**)
- **si** - response signatur (**string**)
- **sc** - operation success (**bool**)
- **cd** - operation execution code (**uint**)
- **er** - error message (**string**)
- **val** - answer data:
  - **am** - fixed amount of the promotional code (**string**)
  - **mc** - the minimum rate coefficient. If you specify “0”, then the player can choose to bet with any coefficient (**string**)
  - **gts** - an array of game types that should be used for betting (see the “**Supplement**” section for possible game types). If the array is empty, the player can bet on any games (**int[]**)
  - **bt** - is a type of bet: 1 - express, 2 
  - single. If 0 is specified, then the bet can be of any type (**int**)
  - **ec** - is the number of bet outcomes. For single bet type, it should be equal to 1, for express it should be equal to 2 or more. If you specify 0, the player can select any number of the outcome of betting options, but it will take into account the type of the bet (**int**)
  - **gtl** - An array of bet limits by game type (**<int,int>[]**), where **gt** is the type of game and c is the number of bets that can be placed on that type of game. If this restriction is not required, then the **gtl** parameter can be omitted, or its value must be an empty array

**An error response example**

```json
{
    "ti": 1516181928,
    "si": "G48jxamvRvNJQLV+Gyn1Yg==",
    "sc": false,
    "cd": 19,
    "er": "The promotional code has already been used",
    "val": null
}
```

**Error codes "cd":**
- 1 - Request signature is invalid
- 2 - Request timed out
- 3 - User not found
- 4 - No interaction found token
- 5 - Invalid Token
- 6 - Token is out of date
- 18 - Request data error
- 19 - Promo code has already been used
- 20 - The specified promotional code was not found
- 21 - Insufficient registration code to use code
- 22 - Free bet promo code is over
- 23 - User is not allowed to use promo code data
- 1000 - System error API

# An addition

Language code list


|Code  | Value  |
|--|--|
| AR | Arabic |
| BN | Bengali |
| CS | Czech |
| ES | Spanish |
| HI | Hindu |
| HU | Hungarian |
| KO | Korean |
| PT | Portuguese |
| RU | Russian |
| SK | Slovak |
| TR | Turkish |


**Games code list**
|Game  | Code  |
|--|--|
|Infinitive BlackJack | 1 |
|Infinitive Roulette  | 2 |
|Infinitive Poker     | 3 |
|Infinitive Baccarat  | 4 |



