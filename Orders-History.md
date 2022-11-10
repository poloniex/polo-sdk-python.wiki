## Orders History

<a href="../blob/master/polosdk/rest/orders.py#L320"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_history

```python
get_history(account_type=None, hide_cancel=None, start_time=None, end_time=None, begins_from=None, **kwargs)
```

Get a list of historical orders in an account.

**Args:**
- <b>`account_type`</b> (str, optional): SPOT is the default and only supported one.
- <b>`hide_cancel`</b> (bool, optional): true or false. Whether canceled orders should not be retrieved.  (Default: false)
- <b>`start_time`</b> (int, optional): (milliseconds since UNIX epoch) Orders updated before startTime will not be  retrieved.
- <b>`end_time`</b> (int, optional): (milliseconds since UNIX epoch) Orders updated after endTime will not be retrieved.
- <b>`begins_from`</b> (int, optional): An 'orderId'. The query begins at ‘from'.

**Keyword Args:**
- <b>`type`</b> (str, optional): MARKET, LIMIT, LIMIT_MAKER. (Default: all types)
- <b>`side`</b> (str, optional): BUY, SELL. (Default: both sides)
- <b>`symbol`</b> (str, optional): Any supported symbol. (Default: all symbols)
- <b>`direction`</b> (str, optional): PRE, NEXT The direction before or after ‘from'.
- <b>`states`</b> (str, optional): FAILED, FILLED, CANCELED. PARTIALLY_CANCELED Multiple states can be specified and separated with comma. (Default: all states)
- <b>`limit`</b> (int, optional): The max number of orders could be returned. (Default: 100)

**Returns:**

 A list of json objects with order history information:
```
[
    {
        'id': (str) Order id,
        'clientOrderId': (str) User specified id,
        'symbol': (str) The symbol the trade is for, like BTC_USDT,
        'accountType': (str) Account type,
        'side': (str) Possible sides(BUY, SELL),
        'type': (str) Possible types(MARKET, LIMIT, LIMIT_MAKER),
        'timeInForce': (str) Possible values(GTC, IOC, FOK),
        'price': (str) Price for the order,
        'avgPrice': (str) avgPrice = filledAmount/filledQuantity,
        'quantity': (str) Quote units to be traded for order,
        'amount': (str) Base units to be traded for order,
        'filledQuantity': (str) Quote units already traded on order,
        'filledAmount': (str) Base units already traded on order,
        'state': (str) Possible states(PENDING_NEW, NEW, PARTIALLY_FILLED, FILLED, PENDING_CANCEL, PARTIALLY_CANCELED, CANCELED, REJECTED, EXPIRED, FAILED),
        'orderSource': (str) Possible values(API, APP, WEB),
        'createTime': (int) Create time,
        'updateTime': (int) Update time
    },
    {...},
    ...
]
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.orders().get_history(symbol='BTC_USDT')
print(response)
```

## Smart Orders History

<a href="../blob/master/polosdk/rest/smartorders.py#L321"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_history
```python
get_history(account_type=None, hide_cancel=None, start_time=None, end_time=None, begins_from=None, **kwargs)
```

Get a list of historical smart orders in an account.

**Args:**
- <b>`account_type`</b> (str, optional): SPOT is the default and only supported one.
- <b>`hide_cancel`</b> (bool, optional): true or false. Whether canceled orders should not be retrieved.  (Default: false)
- <b>`start_time`</b> (int, optional): (milliseconds since UNIX epoch) Orders updated before startTime will not be retrieved.
- <b>`end_time`</b> (int, optional): (milliseconds since UNIX epoch) Orders updated after endTime will not be retrieved.
- <b>`begins_from`</b> (int, optional): An 'orderId'. The query begins at ‘from'.

**Keyword Args:**
- <b>`type`</b> (str, optional): MARKET, LIMIT, LIMIT_MAKER. (Default: all types)
- <b>`side`</b> (str, optional): BUY, SELL. (Default: both sides)
- <b>`symbol`</b> (str, optional): Any supported symbol. (Default: all symbols)
- <b>`direction`</b> (str, optional): PRE, NEXT The direction before or after ‘from'.
- <b>`states`</b> (str, optional): FAILED, FILLED, CANCELED. PARTIALLY_CANCELED Multiple states can be specified and separated with comma. (Default: all states)
- <b>`limit`</b> (int, optional): The max number of orders could be returned. (Default: 100)

**Returns:**

 A list of json objects with smart order history information:
```
[
    {
        'id': (str) Order id,
        'clientOrderId': (str) User specified id,
        'symbol': (str) The symbol the trade is for, like BTC_USDT,
        'accountType': (str) Account type,
        'side': (str) Possible sides(BUY, SELL),
        'type': (str) Possible types(MARKET, LIMIT, LIMIT_MAKER),
        'timeInForce': (str) Possible values(GTC, IOC, FOK),
        'price': (str) Price for the order,
        'avgPrice': (str) avgPrice = filledAmount/filledQuantity,
        'quantity': (str) Quote units to be traded for order,
        'amount': (str) Base units to be traded for order,
        'filledQuantity': (str) Quote units already traded on order,
        'filledAmount': (str) Base units already traded on order,
        'state': (str) Possible states(PENDING_NEW, NEW, PARTIALLY_FILLED, FILLED, PENDING_CANCEL, PARTIALLY_CANCELED, CANCELED, REJECTED, EXPIRED, FAILED),
        'orderSource': (str) Possible values(API, APP, WEB),
        'createTime': (int) Create time,
        'updateTime': (int) Update time
    },
    {...},
    ...
]
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

 ```python
response = client.smartorders().get_history(symbol='BTC_USDT')
print(response)
```