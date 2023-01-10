## Create Order
<a href="../blob/master/polosdk/rest/accounts.py#L59"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>
### create
``` python
create(time_in_force=None, account_type=None, client_order_id=None, stop_price=None, **kwargs)
```
Create a smart order for an account.



***Args:***

 - <b>`time_in_force`</b> (str, optional): GTC, IOC, FOK (Default: GTC)
 - <b>`account_type`</b> (str, optional): SPOT is the default and only supported one.
 - <b>`client_order_id`</b> (str, optional): Custom client order id, Maximum 64-character length.
 - <b>`stop_price`</b> (str, optional): Cannot be negative.  

***Keyword Args:***
 - <b>`symbol`</b> (str, required): The symbol to trade, like BTC_USDT.
 - <b>`side`</b> (str, required): Possible sides(BUY, SELL).
 - <b>`quantity`</b> (str, required): Quote units to be traded for smart order. Cannot be negative.
 - <b>`type`</b> (str, optional): STOP, STOP_LIMIT (Default: STOP if price not specified or STOP_LIMIT if price is specified)
 - <b>`price`</b> (str, optional): Required for STOP_LIMIT.
 - <b>`amount`</b> (str, optional): Base units to be traded for smart order. Cannot be negative.  

**Returns:**

json object with order id and client order id:
```
{
    'id': (str) Smart order id,
    'clientOrderId': (str) ClientOrderId user specifies in request or an empty string
}
```

**Raises:**


 - <b>`RequestError`</b>: An error occurred communicating with trade engine.  

**Example:**

```
response = client.smartorders().create(client_order_id='999999910',
                                       time_in_force='FOK',
                                       quantity='10',
                                       side='BUY',
                                       price='60100.00',
                                       symbol='BTC_USDT',
                                       type='STOP_LIMIT',
                                       stop_price='60000.00')
print(response)
```
## Cancel Replace Order
<a href="../blob/master/polosdk/rest/accounts.py#L237"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>
### cancel_replace
``` python
cancel_replace(order_id, time_in_force=None, proceed_on_failure=None, client_order_id=None, **kwargs)
```
Cancel an existing untriggered smart order and place a new smart order on the same symbol with details from
existing smart order unless amended by new parameters. The replacement smart order can amend price, stopPrice,
quantity, amount, type, and timeInForce fields. Specify the existing smart order id in the path; if id is a
clientOrderId, prefix with cid: e.g. cid:myId-1. The proceedOnFailure flag is intended to specify whether to
continue with new smart order placement in case cancelation of the existing smart order fails.



***Args:***

 - <b>`order_id`</b> (int, required): Id of original order
 - <b>`client_order_id`</b> (str, optional): clientOrderId of the new order*
 - <b>`time_in_force`</b> (str, optional): Amended timeInForce; GTC, IOC, FOK (Default: GTC)
 - <b>`proceed_on_failure`</b> (str, optional): If set to true then new smart order will be placed even if cancelation of the existing smart order fails; if set to false (DEFAULT value) then new smart order will not be placed if the cancelation of the existing smart order fails.   

***Keyword Args:***
 - <b>`price`</b> (str, optional): Amended price
 - <b>`quantity`</b> (str, optional): Amended quantity
 - <b>`amount`</b> (str, optional): Amended amount (needed for MARKET buy)
 - <b>`type`</b> (str, optional): Amended type; MARKET, LIMIT, LIMIT_MAKER (for placing post only orders)  

**Returns:**

json object with order id and client order id:
```
{
    'id': (str) Smart order id,
    'clientOrderId': (str) ClientOrderId user specifies in request or an empty string
}
```

**Raises:**


 - <b>`RequestError`</b>: An error occurred communicating with trade engine.  

**Example:**

```
response = client.smartorders().cancel_replace(order_id, price='19000', proceed_on_failure=True)
print(response)
```
## Open Orders
<a href="../blob/master/polosdk/rest/accounts.py#L20"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>
### get_all
``` python
get_all(**kwargs)
```
Get a list of (pending) smart orders for an account.



***Keyword Args:***
 - <b>`limit`</b> (int, optional): The max number of smart orders could be returned.  

**Returns:**

A list of json objects with smart order information:
```
[
    {
        'id': (str) Smart order id,
        'clientOrderId': (str) User specified id or an empty string,
        'symbol': (str) The symbol to trade, like BTC_USDT,
        'state': (str) order state: PENDING_NEW,
        'accountType': (str) Account type,
        'side': (str) Possible sides(BUY, SELL),
        'type': (str) Possible types(STOP, STOP_LIMIT),
        'timeInForce': (str) Possible values(GTC, IOC, FOK),
        'quantity': (str) Quote units to be traded for order,
        'price': (str) Price for the order,
        'amount': (str) Base units to be traded for order,
        'stopPrice': (str) stop price,
        'createTime': (int) Create time,
        'updateTime': (int) Update time
    },
    {...}
    ...
]
```

**Raises:**


 - <b>`RequestError`</b>: An error occurred communicating with trade engine.  

**Example:**

```
response = client.smartorders().get_all()
print(response)
```
## Order Details
<a href="../blob/master/polosdk/rest/accounts.py#L164"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>
### get_by_id
``` python
get_by_id(order_id=None, client_order_id=None)
```
Get a smart order’s status. {id} can be smart order’s id or its clientOrderId. If smart order’s state is
TRIGGERED, the response will include the triggered order’s data. order_id or client_order_id is required.



***Args:***

 - <b>`order_id`</b> (str, optional): Order id
 - <b>`client_order_id`</b> (str, optional): Client order id  

**Returns:**

Json object with order's status:
```
{
    'id': (str) Smart order id,
    'clientOrderId': (str) User specified id or an empty string,
    'symbol': (str) The symbol to trade, like BTC_USDT,
    'state': (str) order state: PENDING_NEW, PENDING_CANCEL, CANCELED, REJECTED, EXPIRED, TRIGGERED, FAILED,
    'accountType': (str) Account type,
    'side': (str) Possible sides(BUY, SELL),
    'type': (str) Possible types(STOP, STOP_LIMIT),
    'timeInForce': (str) Possible values(GTC, IOC, FOK),
    'quantity': (str) Quote units to be traded for smart order,
    'price': (str) Price for the order,
    'amount': (str) Base units to be traded for smart order,
    'stopPrice': (str) stop price,
    'createTime': (int) Create time,
    'updateTime': (int) Update time,
    'triggeredOrder': (json) The triggered order's data. This will only be displayed when the smart order's
                             state is TRIGGERED.
}
```
triggeredOrder:
```
{
    'id': (str) Order id,
    'clientOrderId': (str) User specified id or an empty string,
    'symbol': (str) The symbol to trade, like BTC_USDT,
    'state': (str) Possible states(PENDING_NEW, NEW, PARTIALLY_FILLED, FILLED, PENDING_CANCEL,
                                   PARTIALLY_CANCELED, CANCELED, REJECTED, EXPIRED, FAILED),
    'accountType': (str) Account type,
    'side': (str) Possible sides(BUY, SELL),
    'type': (str) Possible types(MARKET, LIMIT, LIMIT_MAKER),
    'timeInForce': (str) Possible values(GTC, IOC, FOK),
    'quantity': (str) Quote units to be traded for order,
    'price': (str) Price for the order,
    'avgPrice': (str) avgPrice = filledAmount/filledQuantity,
    'amount': (str) Base units to be traded for order,
    'filledQuantity': (str) Quote units already filled,
    'filledAmount': (str) Base units already filled,
    'createTime': (int) Create time,
    'updateTime': (int) Update time
}
```

**Raises:**


 - <b>`RequestError`</b>: An error occurred communicating with trade engine.  

**Example:**

```
#Get smart order by client order id
response = client.smartorders().get_by_id(client_order_id='123Abc')
print(response)

#Get smart order by order id
response = client.smartorders().get_by_id(order_id='21934611974062080')
print(response)
```
## Cancel Order by Id
<a href="../blob/master/polosdk/rest/accounts.py#L289"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>
### cancel_by_id
``` python
cancel_by_id(order_id=None, client_order_id=None)
```
Cancel a smart order by its id. order_id or client_order_id is required.



***Args:***

 - <b>`order_id`</b> (str, optional): Smart order's id
 - <b>`client_order_id`</b> (str, optional): Smart order's clientOrderId  

**Returns:**

Json object with information on deleted order:
```
{
    'orderId': (str) The smart order id,
    'clientOrderId': (str) clientOrderId of the order,
    'state': (str) Order's state (CANCELLED),
    'code': (int) Response code,
    'message': (str) Response message
}
```

**Raises:**


 - <b>`RequestError`</b>: An error occurred communicating with trade engine.  

**Example:**

```
#Cancel smart order by client order id
response = client.smartorders().cancel_by_id(client_order_id='123Abc')
print(response)

#Cancel smart order by order id
response = client.smartorders().cancel_by_id(order_id='21934611974062080')
print(response)
```
## Cancel Multiple Orders by Id
<a href="../blob/master/polosdk/rest/accounts.py#L329"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>
### cancel_by_multiple_ids
``` python
cancel_by_multiple_ids(order_ids=None, client_order_ids=None)
```
Batch cancel one or many active smart orders in an account by IDs. Order_ids or client_order_ids is required.



***Args:***

 - <b>`order_ids`</b> (str, optional): List of smart order ids
 - <b>`client_order_ids`</b> (str, optional): List of client smart order ids  

**Returns:**

List of json objects with information on deleted smart orders:
```
[
    {
        'orderId': (str) The smart order id,
        'clientOrderId': (str) clientOrderId of the smart order,
        'state': (str) smart Order's state (PENDING_CANCEL),
        'code': (int) Response code,
        'message': (str) Response message
    },
    {...},
    ...
]
```

**Raises:**


 - <b>`RequestError`</b>: An error occurred communicating with trade engine.  

**Example:**

```
#Cancel multiple smart orders
response = client.smartorders().cancel_by_multiple_ids(
                    order_ids=["12345", "67890"],
                    client_order_ids=["33344", "myId-1"])
print(response)
```
## Cancel All Orders
<a href="../blob/master/polosdk/rest/accounts.py#L116"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>
### cancel
``` python
cancel(symbol=None, account_type=None)
```
Batch cancel all smart orders in an account. symbol or account_type is required.



***Args:***

 - <b>`symbol`</b> (str[], optional): If symbols are specified then all orders with those symbols will be canceled. If symbols are not specified or array is empty, it will cancel user's all orders for all symbols.
 - <b>`account_type`</b> (str[], optional): SPOT is the only supported one.  

**Returns:**

A list of json objects with information on all deleted orders:
```
[
    {
        'orderId': (str) The order id,
        'clientOrderId': (str) clientOrderId of the order,
        'state': (str) Order's state (PENDING_CANCEL),
        'code': (int) Response code,
        'message': (str) Response message
    },
    {...},
    ...
]
```

**Raises:**


 - <b>`RequestError`</b>: An error occurred communicating with trade engine.  

**Example:**

```
#Cancel all smart orders on 'BTC_USDT'
response = client.smartorders().cancel(symbol='BTC_USDT')
print(response)

#Cancel all smart orders on 'SPOT' account
response = client.smartorders().cancel(account_type='SPOT')
print(response)
```
