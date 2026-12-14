# G-Caisse - API

REST API for the [G-Caisse](https://github.com/Reine-chimene/g-caisse-mobile) savings group (tontine) mobile app.

## Features

- User sign-up and login
- Balance, transaction history and trust score (a default value for now)
- Online payment through NotchPay, with a confirmation webhook
- List of tontines

## Stack

Node.js, Express 5, PostgreSQL (`pg`), dotenv.

## Run locally

```bash
npm install
# create a .env file: DB_USER, DB_PASSWORD, DB_HOST, DB_PORT, DB_NAME, NOTCHPAY_KEY
node server.js   # port 3000 by default
```
