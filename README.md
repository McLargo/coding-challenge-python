# Coding challenge - Python

Hello and welcome to this Coding challenge for Python developers!

In this challenge, you will require to implement some basic functionality in
Python. You have total freedom on how to implement the required functionality,
just make sure decisions you take are documented.

## The challenge

Imagine you are in a microservices architecture. You are assigned to a new
balance domain, where two services are required:

1. Read events about balance changes. Payload format of the event is:

```json
{
    "user_id": "string",
    "amount": float,
    "currency": "string",
    "timestamp": "string"
}
```

Data types are self-explanatory:

- **user_id** is the identifier of the user.
- **amount** is the amount related to the user's balance.
- **currency** is the currency of the amount (e.g. "USD", "EUR")
- **timestamp** is the time when the event was created.

Keep in mind that we may receive multiple events for the same user and currency,
and the amount can be positive or negative.

2. Expose a REST API to get the balances for an user. The endpoint should look
   like this:

```bash
GET /{user_id}/balance
```

Expected response:

```json
{
    "balances": [
        {
            "currency": "string",
            "amount": Decimal
        },
        ...
    ]
```

In the response, **balances** is a list of the total balance by currency for the
user in the path.

## Requirements

- Use python 3.13+.
- You can use any python frameworks/libraries you want.
- You can use any messaging system you want (Kafka, RabbitMQ, etc.). Even, if
  you struggled to implement a messaging system, you can simulate the process to
  consume the events.
- You can use any data storage you want (in-memory, file-based, database, etc.)
- No need to implement authentication or authorization for REST API.

## Submission

- Please fork this repository and add your implementation there.
- Make sure to include a SOLUTION.md file with instructions on how to run your
  code and documentation of your decisions.
- Once you finish, please share the link to your repository.
