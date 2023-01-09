## Account Information

<a href="../blob/master/polosdk/rest/accounts.py#L20"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_accounts

```python
get_accounts()
```

Get a list of all accounts of a user.



**Returns:**

 A list of json objects with account information:
```
{
    'accountId': (str) Account ID,
    'accountType': (str) Account type. Currently only SPOT is supported,
    'accountState': (str) Account's state, e.g. NORMAL, LOCKED
}
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.accounts().get_accounts()
print(response)
```

## Account Balances

<a href="../blob/master/polosdk/rest/accounts.py#L41"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_balances

```python
get_balances(account_type=None)
```

Get a list of all accounts of a user with each account’s id, type and balances (assets).

**Args:**
- <b>`account_type`</b> (str, optional): The account type. e.g. SPOT. Default will show all account types if not  specified. Currently only SPOT is supported.



**Returns:**

 A list of json objects with account information:
```
[
    {
        'accountId': (str) Account ID,
        'accountType': (str) Account type. Currently only SPOT is supported,
        'balances':
        [
            {
                'currencyId': (str) Currency id,
                'currency': (str) Currency name,
                'available': (str) Available amount for the currency,
                'hold': (str) Frozen amount for the currency
            },
            {...}
        ]
    },
    {...},
    ...
]
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.accounts().get_balances()
print(response)
```

---

<a href="../blob/master/polosdk/rest/accounts.py#L83"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_account_balances

```python
get_account_balances(account_id)
```

Get a list of all accounts of a user with each account’s id, type and balances (assets).



**Args:**

 - <b>`account_id`</b> (int):  Account id, data from /accounts.



**Returns:**

 A list of json objects with account information:
```
[
    {
        'accountId': (str) Account ID,
        'accountType': (str) Account type. Currently only SPOT is supported,
        'balances':
        [
            {
                'currencyId': (str) Currency id,
                'currency': (str) Currency name,
                'available': (str) Available amount for the currency,
                'hold': (str) Frozen amount for the currency
            },
            {...}
        ]
    }
]
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.accounts().get_account_balances(<accountId>)
print(response)
```

## Account Activity

<a href="../blob/master/polosdk/rest/accounts.py#L242"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### account activity 

```python
get_activity(start_time, end_time, activity_type, begins_from, **kwargs)
```

Get a list of activities such as airdrop, rebates, staking, credit/debit adjustments, and other (historical adjustments).

**Args:**
 
 - <b>`start_time`</b> (int, optional): Trades filled before startTime will not be retrieved.(milliseconds since UNIX epoch)
 - <b>`end_time`</b> (int, optional): Trades filled after endTime will not be retrieved.(milliseconds since UNIX epoch)
 - <b>`activity_type`</b> (int, optional): Type of activity: ALL: 200, AIRDROP: 201, COMMISSION_REBATE: 202, STAKING: 203, REFERAL_REBATE: 204, CREDIT_ADJUSTMENT: 104, DEBIT_ADJUSTMENT: 105, OTHER: 199.  Must use numeric code.
 - <b>`begins_from`</b> (int, optional): It is 'id'. The query begin at ‘from', and the default is 0.

**Keyword Args:**

 - <b>`limit`</b> (int, optional): The max number of records could be returned. Default is 100 and max is 1000.
 - <b>`direction`</b> (str, optional): PRE, NEXT, default is NEXT.
 - <b>`currency`</b> (str, optional): The transferred currency, like USDT. Default is for all currencies, if not specified.


**Returns:**

List of json objects with account activity information:
```      
[
  {
    'id': (str) Activity ID,
    'currency': (str) Currency like BTC, ETH etc,
    'amount': (str) Amount of the activity (can be negative),
    'state': (str) State of the activity (ex. SUCCESS),
    'createTime': (int) Datetime of the activity,
    'description': (str) Activity details,
    'activityType': (int) type of activity
  },
  {...},
  ...
]
```


**Raises:**
 
 - <b>`RequestError`</b>:  An error occurred communicating with trade engine. 



**Example:**

 ```python
response = client.accounts().get_activity()
print(response)
```

## Transfer Balances

<a href="../blob/master/polosdk/rest/accounts.py#L140"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### transfer

```python
transfer(currency, amount, from_account, to_account)
```

Transfer amount of currency from an account to another account for a user.

**Args:**

 - <b>`currency`</b> (str, required):  The currency to transfer, like USDT.
 - <b>`amount`</b> (str, required):  The amount to transfer.
 - <b>`from_account`</b> (str, required):  The account, from which the currency is transferred.
 - <b>`to_account`</b> (str, required):  The account, to which the currency is transferred.


**Returns:**

Reference Transfer Id:
```
{
    'transferId': (str) Transfer ID
}
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.accounts().transfer('USDT', '10.5', 'SPOT', 'FUTURES')
print(response)
```

## Transfer Activity

<a href="../blob/master/polosdk/rest/accounts.py#L171"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_transfers

```python
get_transfers(begins_from=None, start_time=None, end_time=None, **kwargs)
```

Get a list of transfer records of a user.

**Args:**
 - <b>`begins_from`</b> (int, optional):  It is 'transferId'. The query begin at ‘from', and the default is 0.
 - <b>`start_time`</b> (int, optional): Transfers before start time will not be retrieved. (milliseconds since UNIX epoch)
 - <b>`end_time`</b> (int, optional): Transfers after end time will not be retrieved. (milliseconds since UNIX epoch)

**Keyword Args:**
 - <b>`limit`</b> (int, optional):  The max number of records could be returned.
 - <b>`direction`</b> (str, optional):  PRE, NEXT, default is NEXT.
 - <b>`currency`</b> (str, optional):  The transferred currency, like USDT. Default is for all currencies, if not specified.


**Returns:**

List of json objects with account transfer information:
```
[
    {
        'id': (str) Transfer ID,
        'fromAccount': (str) The account, from which the currency is transferred,
        'toAccount': (str) The account, to which the currency is transferred,
        'currency': (str) The transferred currency,
        'amount': (str) The transferred amount,
        'state': (str) The state of transfer operation. (SUCCESS),
        'createTime': (int) The datetime of transfer operation
    },
    {...},
    ...
]
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.accounts().get_transfers()
print(response)
```

---

<a href="../blob/master/polosdk/rest/accounts.py#L214"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_transfer

```python
get_transfer(transfer_id)
```

Get a transfer record of a user by id.

**Args:**

 - <b>`transfer_id`</b> (str, required):  Transfer ID.

**Returns:**

Json object with account transfer information:
```
{
    'id': (str) Transfer ID,
    'fromAccount': (str) The account, from which the currency is transferred,
    'toAccount': (str) The account, to which the currency is transferred,
    'currency': (str) The transferred currency,
    'amount': (str) The transferred amount,
    'state': (str) The state of transfer operation. (SUCCESS),
    'createTime': (int) The datetime of transfer operation
}
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.accounts().get_transfer('501')
print(response)
```

## Fee Info

<a href="../blob/master/polosdk/rest/accounts.py#L118"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_fee_info

```python
get_fee_info()
```

Get fee rate for an account.



**Returns:**

 A list of json objects with account information:
```
{
    'trxDiscount': (boolean) Discount exists if using TRX,
    'makerRate': (str) Maker rate,
    'takerRate': (str) Taker rate,
    'volume30D': (str) 30 days volume in USDT
}
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.accounts().get_fee_info()
print(response)
```