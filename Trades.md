## Trade History

<a href="../blob/master/polosdk/rest/orders.py#L389"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_all_trades

```python
get_all_trades(end_time=None, start_time=None, **kwargs)
```

Get a list of all trades for an account.

**Args:**
- <b>`end_time`</b> (int, optional): (milliseconds since UNIX epoch) Trades filled after endTime will not be retrieved.
- <b>`start_time`</b> (int, optional): (milliseconds since UNIX epoch) Trades filled before startTime will not be retrieved.

**Keyword Args:**
- <b>`limit`</b> (int, optional): Default and max value is 100.

**Returns:**

 A list of json objects with all trades made for account:
```
[
    {
        'id': (str) Trade id,
        'symbol': (str) The trading symbol, like BTC_USDT,
        'accountType': (str) Account type,
        'orderId': (str) The associated order's id,
        'side': (str) Possible sides(BUY, SELL),
        'type': (str) Possible types(MARKET, LIMIT, LIMIT_MAKER),
        'matchRole': (str) Possible values(MAKER, TAKER),
        'createTime': (int) Trade create time,
        'price': (str) Price for the order,
        'quantity': (str) Quote units,
        'amount': (str) Base units,
        'feeCurrency': (str) Fee currency name,
        'feeAmount': (str) Fee amount
    },
    {...},
    ...
]
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.orders().get_all_trades(limit=5)
print(response)
```

## Trades by Order Id

<a href="../blob/master/polosdk/rest/trades.py#L444"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_trades

```python
get_trades(order_id)
```

Get a list of all trades for an order specified by its orderId.



**Args:**

 - <b>`order_id`</b> (str, required):  The associated order's id.



**Returns:**

 A list of json objects with all trades made for account:
```
[
    {
        'id': (str) Trade id,
        'symbol': (str) The trading symbol, like BTC_USDT,
        'accountType': (str) Account type,
        'orderId': (str) The associated order's id,
        'side': (str) Possible sides(BUY, SELL),
        'type': (str) Possible types(MARKET, LIMIT, LIMIT_MAKER),
        'matchRole': (str) Possible values(MAKER, TAKER),
        'createTime': (int) Trade create time,
        'price': (str) Price for the order,
        'quantity': (str) Quote units,
        'amount': (str) Base units,
        'feeCurrency': (str) Fee currency name,
        'feeAmount': (str) Fee amount,
        'pageId': (str) A trade Id that can be used as query param 'from',
        'clientOrderId': (str) Order's clientOrderId
    },
    {...},
    ...
]
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.orders().get_trades('21934611974062080')
print(response)
```