## Prices

<a href="../blob/master/polosdk/rest/markets.py#L139"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_prices

```python
get_prices()
```

Get latest trade price for all symbols.



**Returns:**

 A list of json objects with the latest price data:
```
[
    {
        'symbol': (str) Symbol name,
        'price': (str) Current price,
        'time': (int) Time the record was created,
        'dailyChange': (str) Daily change in decimal,
        'ts': (int) Time the record was pushed
    },
    {...},
    ...
]
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

```python
response = client.markets().get_prices()
print(response)
```

---

<a href="../blob/master/polosdk/rest/markets.py#L111"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_price

```python
get_price(symbol)
```

Get latest trade price for a symbol.



**Args:**

 - <b>`symbol`</b> (str, required):  Symbol name.



**Returns:**

 A json object with the latest price data:
```
{
    'symbol': (str) Symbol name,
    'price': (str) Current price,
    'time': (int) Time the record was created,
    'dailyChange': (str) Daily change in decimal,
    'ts': (int) Time the record was pushed
}
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

```python
response = client.markets().get_price('BTC_USDT')
print(response)
```

## Order Book

<a href="../blob/master/polosdk/rest/markets.py#L79"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_orderbook

```python
get_orderbook(symbol, **kwargs)
```

Get latest trade price for a symbol.



**Args:**

 - <b>`symbol`</b> (str, required):  Symbol name.

**Keyword Args:**
 - <b>`scale`</b> (str, optional):  Controls aggregation by price.
 - <b>`limit`</b> (int, optional):  Maximum number of records returned. The default value of limit is 10. Valid limit values are:  5, 10, 20, 50, 100, 150.





**Returns:**

 A json object with the order book for the requested symbol:
```
{
    'time': (int) time the record was created,
    'scale': (str) controls aggregation by price,
    'asks': (str[]) list of asks,
    'bids': (str[]) list of bids,
    'ts': (int) time the record was pushed
}
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

```python
response = client.markets().get_orderbook('BTC_USDT')
print(response)
```

## Candles

<a href="../blob/master/polosdk/rest/markets.py#L20"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_candles

```python
get_candles(symbol, interval, start_time=None, end_time=None, **kwargs)
```

Returns OHLC for a symbol at given timeframe (interval).



**Args:**

 - <b>`symbol`</b> (str, required):  Symbol name.
 - <b>`interval`</b> (str, required):  The unit of time to aggregate data by. Valid values: MINUTE_1, MINUTE_5,  MINUTE_10, MINUTE_15, MINUTE_30, HOUR_1, HOUR_2, HOUR_4, HOUR_6, HOUR_12, DAY_1,  DAY_3, WEEK_1 and MONTH_1.
 - <b> `start_time`</b> (int, optional): Filters by time. The default value is 0.
 - <b> `end_time`</b> (int, optional): Filters by time. The default value is current time.

**Keyword Args:**
 - <b>`limit`</b> (int, optional):  Maximum number of records returned. The default value is 100 and the max value is 500.

**Returns:**

 The response is a list of candles data values displayed in an array in the following order:
```
[
    [
        low (str): Lowest price over the interval,
        high (str): Highest price over the interval,
        open (str): Price at the start time,
        close (str): Price at the end time,
        amount (str): Quote units traded over the interval,
        quantity (str): Base units traded over the interval,
        buyTakerAmount (str): Quote units traded over the interval filled by market buy orders,
        buyTakerQuantity (str): Base units traded over the interval filled by market buy orders,
        tradeCount (int): Count of trades,
        ts (int): Time the record was pushed,
        weightedAverage (str): Weighted average over the interval,
        interval (str): The selected interval,
        startTime (int): Start time of interval,
        closeTime (int): Close time of interval
    ],
    [...],
    ...
]
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

```python
response = client.markets().get_candles('BTC_USDT', 'HOUR_4')
print(response)
```

## Trades

<a href="../blob/master/polosdk/rest/markets.py#L235"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_trades

```python
get_trades(symbol, **kwargs)
```

Gets a list of recent trades.



**Args:**

 - <b>`symbol`</b> (str, required):  Symbol name.

**Keyword Args:**
 - <b>`limit`</b> (int, optional):  Maximum number of records returned. The default value is 500, and max value is 1000.



**Returns:**

 A list of json objects with recent trades:
```
[
    {
        'id': (str) Trade id,
        'price': (str) Trade price,
        'quantity': (str) Base units traded,
        'amount': (str) Quote units traded,
        'takerSide': (str) Taker's trade side (BUY, SELL),
        'ts': (int) Time the trade was pushed,
        'createTime': (int) Time the trade was created
    },
    {...},
    ...
]
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.


**Example:**

```python
response = client.markets().get_trades('BTC_USDT')
print(response)
```

## Ticker

<a href="../blob/master/polosdk/rest/markets.py#L201"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_ticker24h

```python
get_ticker24h(symbol)
```

Retrieve ticker in last 24 hours for a given symbol.



**Args:**

 - <b>`symbol`</b> (str, required):  Symbol name.



**Returns:**

 A json object with the 24 hour ticker information:
```
{
    'symbol': (str) Symbol name,
    'open': (str) Price at the start time,
    'low': (str) Lowest price over the last 24h,
    'high': (str) Highest price over the last 24h,
    'close': (str) Price at the end time,
    'quantity': (str) Base units traded over the last 24h,
    'amount': (str) Quote units traded over the last 24h,
    'tradeCount': (int) Count of trades,
    'startTime': (int) Start time for the 24h interval,
    'closeTime': (int) Close time for the 24h interval,
    'displayName': (str) Symbol display name,
    'dailyChange': (str) Daily change in decimal,
    'ts': (int) Time the record was pushed
}
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.



**Example:**

```python
response = client.markets().get_ticker24h('BTC_USDT')
print(response)
```

---

<a href="../blob/master/polosdk/rest/markets.py#L166"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### get_ticker24h_all

```python
get_ticker24h_all()
```

Retrieve ticker in last 24 hours for all symbols.



**Returns:**

 A json object with a list of 24 hour ticker information:
```
[
    {
        'symbol': (str) Symbol name,
        'open': (str) Price at the start time,
        'low': (str) Lowest price over the last 24h,
        'high': (str) Highest price over the last 24h,
        'close': (str) Price at the end time,
        'quantity': (str) Base units traded over the last 24h,
        'amount': (str) Quote units traded over the last 24h,
        'tradeCount': (int) Count of trades,
        'startTime': (int) Start time for the 24h interval,
        'closeTime': (int) Close time for the 24h interval,
        'displayName': (str) Symbol display name,
        'dailyChange': (str) Daily change in decimal,
        'ts': (int) Time the record was pushed
    },
    {...},
    ...
]
```


**Raises:**

 - <b>`RequestError`</b>:  An error occurred communicating with trade engine.


**Example:**

```python
response = client.markets().get_ticker24h_all()
print(response)
```