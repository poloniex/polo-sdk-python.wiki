## Deposit Addresses

<a href="../blob/master/polosdk/rest/wallets.py#L21"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_deposit_addresses

```python
get_deposit_addresses(currency=None)
```

Get all deposit addresses for a user.

**Args:**

 - <b>`currency`</b> (str, optional):  The currency to display for the deposit address. If not specified, the deposit address of all currencies will be displayed.


**Returns:**

Dictionary of currency deposit address':
```
{
    'currency': (str) The deposit address for the currency
    ...
}
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.wallets().get_deposit_addresses()
print(response)
```

## Generate Address

<a href="../blob/master/polosdk/rest/wallets.py#L126"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### create_address

```python
create_address(currency)
```

Create a new address for a currency.

**Args:**

 - <b>`currency`</b> (str, required):  The currency to use for the deposit address.


**Returns:**

Json object with newly created address':
```
{
    'address': (str) The newly created address
}
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.wallets().create_address('TRX')
print(response)
```

## Withdraw Currency

<a href="../blob/master/polosdk/rest/wallets.py#L149"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### withdraw_currency

```python
withdraw(currency, amount, address)
```

Immediately places a withdrawal for a given currency, with no email confirmation. In order to use this method, withdrawal privilege must be enabled for your API key.

For currencies where there are multiple networks to choose from (like USDT or BTC), you can specify the chain by setting the "currency" parameter to be a multiChain currency name, like USDTTRON, USDTETH, or BTCTRON. You can get information on these currencies, like fees or if they"re disabled, by adding the "includeMultiChainCurrencies" optional parameter to the /currencies endpoint.

**Args:**

 - <b>`currency`</b> (str, required):  Currency name.
 - <b>`amount`</b> (str, required):  Withdrawal amount.
 - <b>`address`</b> (str, required):  Withdrawal address.


**Returns:**

Json object with the withdrawal reference ID:
```
{
    'withdrawalRequestsId': (int) The withdrawal reference ID
}
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.wallets().withdraw('ETH', '1.50', '0xbb8d0d7c346daecc2380dabaa91f3ccf8ae232fb4')
print(response)
```

## Wallet Activity

<a href="../blob/master/polosdk/rest/wallets.py#L49"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_activity

```python
get_activity(start=0, end=None, activity_type=None)
```

Get adjustment, deposit, and withdrawal activity history within a range window for a user.

**Args:**

 - <b>`start`</b> (str, required):  The start UNIX timestamp of activities in seconds.  Default 0.
 - <b>`end`</b> (str, required):  The end UNIX timestamp of activities in seconds. Default current time.
 - <b>`activity_type`</b> (str, optional): The type of activity: adjustments, deposits and withdrawals. If no activity
                                          type is specified, activities of all types will be returned.

**Returns:**

Json dictionary with all wallet activity:
```
{
    'adjustments': (Json object) list of adjustments activities,
    'deposits': (Json object) list of deposits activities,
    'withdrawals': (Json object) list of withdrawals activities
}
```

adjustments Field:
```
{
    'currency': (str) the currency of this adjustment,
    'amount': (str) the total value of the adjustment,
    'timestamp': (int) the UNIX timestamp when the adjustment was credited,
    'status': (str) adjustment status (only COMPLETE),
    'category': (str) always adjustment,
    'adjustmentTitle': (str) the type of adjustment,
    'adjustmentDesc': (str) a human-readable description of the adjustment,
    'adjustmentHelp': (str) a help center link to describe the adjustment
}
```

deposits Field:
```
{
    'depositNumber': (int) the unique deposit ID for this deposit,
    'currency': (str) the currency of this deposit,
    'address': (int) the address to which this deposit was sent,
    'amount': (str) the total value of the deposit (network fees will not be included in this),
    'confirmations': (int) the total number of confirmations for this deposit,
    'txid': (str) the blockchain transaction ID of this deposit,
    'timestamp': (int) the UNIX timestamp when this deposit was first noticed,
    'status': (str) the current status of this deposit (either PENDING or COMPLETE)
}
```

withdrawals Field:
```
{
    'withdrawalRequestsId': (int) the unique ID for this withdrawal,
    'currency': (str) the currency of this withdrawal,
    'address': (str) the address to which the withdrawal was made,
    'amount': (str) the total amount withdrawn including the fee,
    'fee': (str) the fee paid to the exchange for this withdrawal,
    'timestamp': (int) the Unix timestamp of the withdrawal,
    'status': (str) the status of the withdrawal (one of PENDING, AWAITING APPROVAL, COMPLETE or
                    COMPLETE ERROR) and optionally the transaction ID of the withdrawal,
    'ipAddress': (str) the IP address which initiated the withdrawal request,
    'paymentID': (str) the paymentID specified for this withdrawal. If none were specified, the field will
                       be null
}
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.wallets().get_activity()
print(response)
```