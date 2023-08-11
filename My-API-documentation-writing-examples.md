Welcome to the api_documentation_writing_sample wiki!
This is my technical writing portfolio

# Sample Stripe API documentation

## Introduction
 -> What is Stripe, What is this API about? What can you use it for? 

## How to connect to the Stripe API
... To connect to the Stripe API you need to use the URL: 
Create an account in Stripe

## How to authenticate to the Stripe API?
Types of authentication supported by the Stripe API
Examples
- bearer token: 
(example of how does it look like)
nhodhibfpvi spifhdbes

## Request and responses of the Stripe API
What are the request you can expect
what can you expect as a response

## Functionality
What can you do using the Stripe API?
- Charges
- Check balance in a credit card
- ...

## Balance
You can use the balance request to check the balance credit card of certain account.

`GET` operation is possible only for this request!
endpoint for this operation:

`**{{baseUrl}}/v1/balance`**
#### Responses

Responses will return standard code.

Response Code 200: OK
`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "mxn",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "mxn",
            "source_types": {
                "card": 0
            }
        }
    ]
}`

#### Parameters
<parameter 1> - This is when you should use it. Type (string, integer, int32, JSON, etc), required (optional/mandatory), enter an example...