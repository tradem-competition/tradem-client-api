# trade'm client API guide
Enabling algorithmic trading on the trade'm platform

## Exchange rates data
In order to get the information about exchange rates, you need to integrate in your algorithm a data source like [CoinBase](https://docs.cloud.coinbase.com/sign-in-with-coinbase/docs) or [CoinGecko](https://www.coingecko.com/api/documentation).

## Transaction request

### POST https://platform.tradem.online/api/transactions
#### Request body: {

`sourceWalletId`: Source wallet ID available from the UI (see below)

`destWalletId`: Destination wallet ID available from the UI (see below)

`amountFromSourceWallet`: [excludable with `amountToDestWallet`] Number of the currency units to sell from the source wallet

`amountToDestWallet`: [excludable with `amountFromSourceWallet`] Number of the currency units to buy

`exchangeRate`: [*OPTIONAL*] Transaction will be rejected if (at the moment of execution) the current exchange rate is lower than given `exchangeRate` (it's always the rate *SOURCE_CURRENCY/DESTINATION_CURRENCY*, see examples below)

#### }

#### Headers:

See Python code example

#### Cookies:

See Python code example

## Wallet valuation request

### GET https://platform.tradem.online/api/wallet/:wallet_id/valuation
#### Query parameters:

`limit`: [*OPTIONAL*] Number of data points to return (to get the latest valuation just pass `?limit=1`, see the example code below)

`fromTime`: [*OPTIONAL*] Get data points after the given time

`toTime`: [*OPTIONAL*] Get data points before the given time

`offset`: [*OPTIONAL*] Omit the given number number of earlier data points to get some later ones

#### Headers:

See Python code example

#### Cookies:

See Python code example

## Create loan request

### POST https://platform.tradem.online/api/accounts/:account_id/loans
#### Request body: {

`currencyId`: `btc` or `eth`

`amount`: Amount of chosen currency

#### }

#### Headers:

See Python code example

#### Cookies:

See Python code example

## Close loan request

### PATCH https://platform.tradem.online/api/accounts/:account_id/loans/loan_id

#### Headers:

See Python code example

#### Cookies:

See Python code example

## Where to find account ID (from URL or UI)
![Account ID](account-id.png "Where to find account ID")

## Where to find wallet IDs
![Wallet IDs](wallet-ids.png "Where to find wallet IDs")

## Alternatively, where to find wallet ID (from URL or UI)
![Wallet ID](wallet-id.png "Alternatively, where to find wallet ID")

## Examples
### Buying BTC for 10 USD
POST https://platform.tradem.online/api/transactions \
Request body: { \
`sourceWalletId`: `<USD_wallet_ID>` \
`destWalletId`: `<BTC_wallet_ID>` \
`amountFromSourceWallet`: 10 \
`exchangeRate`: `<lowest_acceptable_exchange_rate> [USD/BTC rate]` \
}

### Buying 5 BTC for USD
POST https://platform.tradem.online/api/transactions \
Request body: { \
`sourceWalletId`: `<USD_wallet_ID>` \
`destWalletId`: `<BTC_wallet_ID>` \
`amountToDestWallet`: 5 \
`exchangeRate`: `<lowest_acceptable_exchange_rate> [USD/BTC rate]` \
}

### Buying USD for 20 ETH
POST https://platform.tradem.online/api/transactions \
Request body: { \
`sourceWalletId`: `<ETH_wallet_ID>` \
`destWalletId`: `<USD_wallet_ID>` \
`amountFromSourceWallet`: 20 \
`exchangeRate`: `<lowest_acceptable_exchange_rate> [ETH/USD rate]` \
}

### Buying 15 USD for ETH
POST https://platform.tradem.online/api/transactions \
Request body: { \
`sourceWalletId`: `<ETH_wallet_ID>` \
`destWalletId`: `<USD_wallet_ID>` \
`amountToDestWallet`: 15 \
`exchangeRate`: `<lowest_acceptable_exchange_rate> [ETH/USD rate]` \
}

## Example code
**In order to run the example code, you need to set the `TRADEM_EMAIL` and `TRADEM_PASSWORD` environment variables with your login credentials to the trade'm platform. You can see the `export TRADEM_EMAIL=<your_email>` and `export TRADEM_PASSWORD=<your_password>` commands in BASH.**

[example.py](example.py)
```python
from os import environ
import requests

API_KEY = 'AIzaSyBOEvN4OzAePlFp1fSRKWJlioA9r2WPZHw'
AUTH_URL = 'https://www.googleapis.com/identitytoolkit/v3/relyingparty/verifyPassword'
LOGIN_URL = 'https://platform.tradem.online/ui/api/auth/login'
TRANSACTIONS_URL = 'https://platform.tradem.online/api/transactions'
ACCOUNT_ID = '84e6f7eb-753b-473f-b564-d63a16731202'
USD_WALLET_ID = 'e9b83639-f457-4513-ac5f-d0c08321661c'
BTC_WALLET_ID = '4be1e9a5-874d-49b4-8f6e-1349514e15eb'
LOANS_URL = f'https://platform.tradem.online/api/accounts/{ACCOUNT_ID}/loans'
VALUATION_URL = f'https://platform.tradem.online/api/wallet/{BTC_WALLET_ID}/valuation'

data = {
    "email": environ['TRADEM_EMAIL'],
    "password": environ['TRADEM_PASSWORD'],
    "returnSecureToken": True,
}
res = requests.post(AUTH_URL, json=data, params={'key': API_KEY}).json()
id_token = res['idToken']

res = requests.post(LOGIN_URL, headers={
    'Authorization': id_token,
}, verify=False)

cookies = res.cookies.get_dict()
HEADERS = {
    "Content-Type": "application/json",
	"Cache-Control": "no-cache",
	"Pragma": "no-cache",
	"x-content-original": "true"
}

res = requests.post(TRANSACTIONS_URL, headers=HEADERS, cookies=cookies, json={
    "sourceWalletId": USD_WALLET_ID,
    "destWalletId": BTC_WALLET_ID,
    "amountFromSourceWallet": 10,
    "exchangeRate": 0.000001, # the lowest acceptable USD/BTC exchange rate
}, verify=False)

print(res.json())

"""
{
	'jsonapi': {
		'version': '1.0'
	},
	'data': [
		{
			'type': 'Transaction',
			'id': 'db383586-4347-4a6a-93a9-b7b8aa75a422',
			'attributes': {
				'sourceWalletId': '1d0e3ee6-1fac-4246-a869-9c383ae8fa9c',
				'amountFromSourceWallet': '10.00',
				'destWalletId': '030bcff8-1bde-4b89-b814-b9c75cfda896',
				'amountToDestWallet': '0.00022802',
				'exchangeRate': '0.000022801824328360865',
				'creatorId': '4774e5c8-4359-4a38-8205-9561187834f9',
				'state': 'done',
				'createdAt': '2023-12-09T10:00:51.587Z',
				'updatedAt': '2023-12-09T10:00:51.589Z',
				'sourceWalletVersion': '24',
				'sourceWalletBalance': '999770.00',
				'destWalletVersion': '24',
				'destWalletBalance': '0.00526128',
				'comment': None
			}
		}
	]
}
"""

res = requests.post(LOANS_URL, headers=HEADERS, cookies=cookies, json={
    "currencyId": 'btc',
    "amount": 10,
}, verify=False)

loan_data = res.json()
loan_id = loan_data['loan']['id']
print(loan_data)

"""
{
  "loan": {
    "id": "e3e4f9f3-bf35-4e15-8e05-278596108742",
    "accountId": "84e6f7eb-753b-473f-b564-d63a16731202",
    "currencyId": "btc",
    "amount": "10",
    "paidAmount": "0",
    "time": "2026-12-05T08: 49: 56.781Z",
    "closedAt": null,
    "updatedAt": "2026-12-05T08: 49: 56.781Z",
    "createdAt": "2026-12-05T08: 49: 56.781Z",
    "transaction": {
      "id": "0005ebaa-bdb6-458f-a817-db05dc4c0595",
      "sourceWalletId": "e3cf5325-cdaf-4d7d-9808-dcb29654cc5b",
      "amountFromSourceWallet": "10",
      "destWalletId": "4be1e9a5-874d-49b4-8f6e-1349514e15eb",
      "amountToDestWallet": "10",
      "exchangeRate": "1",
      "creatorId": "fd715233-3e73-4fc5-9a9c-db28dc9e98e6",
      "state": "done",
      "comment": "Loan disbursement - Loan ID: e3e4f9f3-bf35-4e15-8e05-278596108742",
      "createdAt": "2026-12-05T08: 49: 56.785Z",
      "updatedAt": "2026-12-05T08: 49: 56.780Z",
      "sourceWalletVersion": "9",
      "sourceWalletBalance": "999990.000",
      "destWalletVersion": "11",
      "destWalletBalance": "10.00132"
    },
    "provisionTransaction": {
      "id": "31035cc2-d827-459c-99e6-67253e9e7c44",
      "sourceWalletId": "e9b83639-f457-4513-ac5f-d0c08321661c",
      "amountFromSourceWallet": "901.6",
      "destWalletId": "82a7e9db-32da-4345-b798-90604ab5d549",
      "amountToDestWallet": "901.6",
      "exchangeRate": "1",
      "creatorId": "fd715233-3e73-4fc5-9a9c-db28dc9e98e6",
      "state": "done",
      "comment": "Loan provision - Loan ID: e3e4f9f3-bf35-4e15-8e05-278596108742",
      "createdAt": "2026-12-05T08: 49: 56.785Z",
      "updatedAt": "2026-12-05T08: 49: 56.780Z",
      "sourceWalletVersion": "9",
      "sourceWalletBalance": "998947.83",
      "destWalletVersion": "3",
      "destWalletBalance": "992.17"
    },
    "provisionAmount": 901.6
  }
}
"""

res = requests.patch(LOANS_URL, headers=HEADERS, cookies=cookies, params={
    'loanId': loan_id,
}, verify=False)

print(res.json())

"""
{
  "result": {
    "id": "0e0e4c93-b7af-4b02-9b68-d439cadb3bc1",
    "amount": "10",
    "paidAmount": 10,
    "time": "2026-12-05T09:07:07.940Z",
    "closedAt": "2026-12-05T09:07:08.468Z",
    "createdAt": "2026-12-05T09:07:07.940Z",
    "updatedAt": "2026-12-05T09:07:08.468Z",
    "accountId": "84e6f7eb-753b-473f-b564-d63a16731202",
    "currencyId": "btc",
    "transaction": {
      "id": "759a62ad-62cd-4131-8563-e6ba29cf9f97",
      "sourceWalletId": "4be1e9a5-874d-49b4-8f6e-1349514e15eb",
      "amountFromSourceWallet": "10",
      "destWalletId": "e3cf5325-cdaf-4d7d-9808-dcb29654cc5b",
      "amountToDestWallet": "10",
      "exchangeRate": "1",
      "creatorId": "fd715233-3e73-4fc5-9a9c-db28dc9e98e6",
      "state": "done",
      "comment": "Loan repayment - Loan ID: 0e0e4c93-b7af-4b02-9b68-d439cadb3bc1",
      "createdAt": "2026-12-05T09:07:08.461Z",
      "updatedAt": "2026-12-05T09:07:08.460Z",
      "sourceWalletVersion": "38",
      "sourceWalletBalance": "0.00352",
      "destWalletVersion": "26",
      "destWalletBalance": "1000000.000"
    },
    "paymentAmount": 10,
    "fullyPaid": true
  }
}
"""

res = requests.get(VALUATION_URL, headers=HEADERS, cookies=cookies, params={
    'limit': 1,
}, verify=False)

print(res.json())

"""
[
	{
		'id': '1abd2171-6d86-4966-bf19-54408789a625',
		'balance': '0.00526128',
		'baseCurrencyBalance': '230.73943225920002',
		'createdAt': '2023-12-09T10:00:51.797Z',
		'updatedAt': '2023-12-09T10:00:51.797Z',
		'walletId': '030bcff8-1bde-4b89-b814-b9c75cfda896',
		'accountValuationId': '4502ae1d-0abf-4656-b871-2b87d56d43c8'
	}
]
"""
```
