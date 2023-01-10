## Subaccount Information
<a href="../blob/master/polosdk/rest/accounts.py#L19"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>
### get_accounts
``` python
get_accounts()
```
Get a list of all the accounts within an Account Group for a user.



**Returns:**

A list of json objects with account information:
```
[
    {
        'accountId': (str) External account ID,
        'accountName': (str) Name of the account,
        'accountState': (str) Account's state, e.g. NORMAL, LOCKED,
        'isPrimary': (str) True if account is primary; False if a subaccount
    },
    {...},
    ...
]
```

**Raises:**


 - <b>`RequestError`</b>: An error occurred communicating with trade engine.  

**Example:**

```
response = client.subaccounts().get_accounts()
print(response)
```
## Subaccount Balances
<a href="../blob/master/polosdk/rest/accounts.py#L45"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>
### get_balances
``` python
get_balances()
```
Get balances information by currency and account type (SPOT and FUTURES) for each account in the account group.
This is only functional for a primary user. A subaccount user can call /accounts/balances for SPOT account type
and the futures API overview for its FUTURES balances.



**Returns:**

A list of json objects with account information:
```
[
    {
        'accountId': (str) External account ID,
        'accountName': (str) Name of the account,
        'accountType': (str) Account type. Currently only SPOT or FUTURES,
        'isPrimary': (str) True if account is primary; False if a subaccount,
        'balances':
        [
            {
                ...
            },
            {...}
        ]
    },
    {...},
    ...
]
```
Balances for spot account:
```
{
    'currency': (str) Currency name,
    'available': (str) Available amount for the currency. can be negative due to margin,
    'hold': (str) Frozen amount for the currency,
    'maxAvailable': (str) Amount of currency that can be transferred
}
```
Balances for future account:
```
{
    'currency': (str) Currency name,
    'accountEquity': (str) Equal to margin Balance + unrealised PNL,
    'unrealisedPNL': (str) Unrealised profit and loss,
    'marginBalance': (str) Equal to positionMargin + orderMargin + frozenFunds + availableBalance,
    'positionMargin': (str) Position margin,
    'orderMargin': (str) Order margin,
    'frozenFunds': (str) Frozen funds,
    'availableBalance': (str) Available balance,
    'pnl': (str) Realised profit and loss
}
```

**Raises:**


 - <b>`RequestError`</b>: An error occurred communicating with trade engine.  

**Example:**

```
response = client.accounts().get_balances()
print(response)
```
<a href="../blob/master/polosdk/rest/accounts.py#L102"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>
### get_account_balances
``` python
get_account_balances(account_id)
```
Get balances information by account_id. This is only functional for a primary user.
A subaccount user can call /accounts/balances for SPOT account type and the futures API overview for its FUTURES
balances.



***Args:***

 - <b>`account_id`</b> (int): Account id  

**Returns:**

A list of json objects with account information:
```
{
    'accountId': (str) External account ID,
    'accountName': (str) Name of the account,
    'accountType': (str) Account type. Currently only SPOT or FUTURES,
    'isPrimary': (str) True if account is primary; False if a subaccount
    'balances':
    [
        {
            ...
        },
        {...}
    ]
}
```
Balances for spot account:
```
{
    'currency': (str) Currency name,
    'available': (str) Available amount for the currency. can be negative due to margin,
    'hold': (str) Frozen amount for the currency,
    'maxAvailable': (str) Amount of currency that can be transferred
}
```
Balances for future account:
```
{
    'currency': (str) Currency name,
    'accountEquity': (str) Equal to margin Balance + unrealised PNL,
    'unrealisedPNL': (str) Unrealised profit and loss,
    'marginBalance': (str) Equal to positionMargin + orderMargin + frozenFunds + availableBalance,
    'positionMargin': (str) Position margin,
    'orderMargin': (str) Order margin,
    'frozenFunds': (str) Frozen funds,
    'availableBalance': (str) Available balance,
    'pnl': (str) Realised profit and loss
}
```

**Raises:**


 - <b>`RequestError`</b>: An error occurred communicating with trade engine.  

**Example:**

```
response = client.accounts().get_account_balances(<accountId>)
print(response)
```
## Subaccount Transfer
<a href="../blob/master/polosdk/rest/accounts.py#L157"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>
### transfer
``` python
transfer(currency, amount, from_account_id, from_account_type, to_account_id, to_account_type)
```
Transfer amount of currency from an account and account type to another account and account type among the
accounts in the account group. Primary account can transfer to and from any subaccounts as well as transfer
between 2 subaccounts across account types. Subaccount can only transfer to the primary account across account
types.



***Args:***

 - <b>`currency`</b> (str, required): The currency to transfer, like USDT.
 - <b>`amount`</b> (str, required): The amount to transfer.
 - <b>`from_account_id`</b> (str, required): The account, from which the currency is transferred.
 - <b>`from_account_type`</b> (str, required): 	From account type. (SPOT or FUTURES)
 - <b>`to_account_id`</b> (str, required): The account, to which the currency is transferred.
 - <b>`to_account_type`</b> (str, required): To account type. (SPOT or FUTURES)  

**Returns:**

Reference Transfer Id:
```
{
    'transferId': (str) Transfer ID
}
```

**Raises:**


 - <b>`RequestError`</b>: An error occurred communicating with trade engine.  

**Example:**

```
response = client.accounts().transfer('USD', '2', '123', 'SPOT', '1234', 'SPOT')
print(response)
```
## Subaccount Transfer Records
<a href="../blob/master/polosdk/rest/accounts.py#L195"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>
### get_transfers
``` python
get_transfers(begins_from=None, start_time=None, end_time=None, from_account_id=None, from_account_type=None, to_account_id=None, to_account_type=None, **kwargs)
```
Get a list of transfer records of a user. Max interval for start and end time is 6 months.
If no start/end time params are specified then records for last 7 days will be returned.



***Args:***

 - <b>`begins_from`</b> (int, optional): It is 'transferId'. The query begin at ‘from', and the default is 0.
 - <b>`start_time`</b> (int, optional): Transfers before start time will not be retrieved. (milliseconds since UNIX epoch)
 - <b>`end_time`</b> (int, optional): Transfers after end time will not be retrieved. (milliseconds since UNIX epoch)
 - <b>`from_account_id`</b> (int, optional): External UID of the from account.
 - <b>`from_account_type`</b> (str, optional): From account type. (SPOT or FUTURES)
 - <b>`to_account_id`</b> (int, optional): External UID of the to account.
 - <b>`to_account_type`</b> (str, optional): To account type. (SPOT or FUTURES)  

***Keyword Args:***
 - <b>`limit`</b> (int, optional): The max number of records could be returned. Default is 100 and max is 1000 records.
 - <b>`direction`</b> (str, optional): PRE, NEXT, default is NEXT.
 - <b>`currency`</b> (str, optional): The transferred currency, like USDT. Default is for all currencies, if not specified.  

**Returns:**

List of json objects with account transfer information:
```
[
    {
        'id': (str) Transfer ID,
        'fromAccountId': (str) External UID of the from account,
        'fromAccountName': (str) Name of the from account,
        'fromAccountType': (str) From account type (SPOT or FUTURES),
        'toAccountId': (str) External UID of the to account,
        'toAccountType': (str) To account type (SPOT or FUTURES),
        'toAccountName': (str) Name of the from account,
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


 - <b>`RequestError`</b>: An error occurred communicating with trade engine.  

**Example:**

```
response = client.subaccounts().get_transfers()
print(response)
```
<a href="../blob/master/polosdk/rest/accounts.py#L267"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>
### get_transfer
``` python
get_transfer(transfer_id)
```
Get a transfer record of a user by id.



***Args:***

 - <b>`transfer_id`</b> (str, required): Transfer ID.  

**Returns:**

Json object with account transfer information:
```
{
    'id': (str) Transfer ID,
    'fromAccountId': (str) External UID of the from account,
    'fromAccountName': (str) Name of the from account,
    'fromAccountType': (str) From account type (SPOT or FUTURES),
    'toAccountId': (str) External UID of the to account,
    'toAccountType': (str) To account type (SPOT or FUTURES),
    'toAccountName': (str) Name of the from account,
    'currency': (str) The transferred currency,
    'amount': (str) The transferred amount,
    'state': (str) The state of transfer operation (SUCCESS),
    'createTime': (int) The datetime of transfer operation
}
```

**Raises:**


 - <b>`RequestError`</b>: An error occurred communicating with trade engine.  

**Example:**

```
response = client.subaccounts().get_transfer('501')
print(response)
```
