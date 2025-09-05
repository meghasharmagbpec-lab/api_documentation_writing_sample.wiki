This is the technical writing portfolio of Megha Sharma.

# Sample Stripe API Documentation
## Introduction to Stripe API
-> What is Stripe; Whats this API all about; Use this API for financial management of online stores.
## How to connect to Stripe API
.... To connect to Stripe API, you need to use the https://api.stripe.com base URL
You also need to register for an account on stripe.com to be able to get the full access.
## How to Authenticate to teh Stripe API
navigate and obtain the api key
Stripe API supports the following types of authentication:
Bearer token
..give an example of how it may look like - token
## Requests and Responses
What are the requests you can use...
What can you expect as a response...
## Functionality
What can you do with this Stripe API.
As a developer, you can use this Stripe API to
 - check balance on the credit card
### Balance
Use the balance request to find out the balance amount in the credit card.
`GET` operation is possible only for this request.
The Endpoit URL for this operation:

`{{baseUrl}}/v1/balance`

Response will return standard codes.
Response code `200: OK`


`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "refund_and_dispute_prefunding": {
        "available": [
            {
                "amount": 0,
                "currency": "usd"
            }
        ],
        "pending": [
            {
                "amount": 0,
                "currency": "usd"
            }
        ]
    }
}`



#### Parameters
parameter1 - this is when you should use it; type optionalMandatory; do we have prefixed value, enter an example....