# mintme_api.MintMeApi

All URIs are relative to *https://www.mintme.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_batch_orders**](MintMeApi.md#cancel_batch_orders) | **DELETE** /dev/api/v2/auth/user/orders/batch | Remove multiple orders in batch
[**cancel_order**](MintMeApi.md#cancel_order) | **DELETE** /dev/api/v2/auth/user/orders/{id} | Remove order of specific market
[**get_active_orders**](MintMeApi.md#get_active_orders) | **GET** /dev/api/v2/auth/orders/active | Returns active orders of a market
[**get_assets**](MintMeApi.md#get_assets) | **GET** /dev/api/v2/open/assets/ | Returns detailed summary for each crypto or deployed token available on the exchange.
[**get_balances**](MintMeApi.md#get_balances) | **GET** /dev/api/v2/auth/user/wallet/balances | Returns wallet balances related to user
[**get_candles**](MintMeApi.md#get_candles) | **GET** /dev/api/v2/open/candles | Historical OHLCV candles, oldest first
[**get_coin_gecko_historical_trades**](MintMeApi.md#get_coin_gecko_historical_trades) | **GET** /dev/api/v2/open/coingecko/historical_trades | CoinGecko historical trades: the latest trades, split into buy and sell.
[**get_coin_gecko_order_book**](MintMeApi.md#get_coin_gecko_order_book) | **GET** /dev/api/v2/open/coingecko/orderbook | CoinGecko order book: orders summed by price, best price first.
[**get_coin_gecko_pairs**](MintMeApi.md#get_coin_gecko_pairs) | **GET** /dev/api/v2/open/coingecko/pairs | CoinGecko pairs: the markets of the summary endpoint.
[**get_coin_gecko_tickers**](MintMeApi.md#get_coin_gecko_tickers) | **GET** /dev/api/v2/open/coingecko/tickers | CoinGecko tickers: 24-hour data of the markets of the summary endpoint.
[**get_currencies**](MintMeApi.md#get_currencies) | **GET** /dev/api/v2/auth/currencies | Returns deployed mintme currencies, eth and bnb tokens list
[**get_currency**](MintMeApi.md#get_currency) | **GET** /dev/api/v2/auth/currencies/{name} | Returns tokens info
[**get_deposit_addresses**](MintMeApi.md#get_deposit_addresses) | **GET** /dev/api/v2/auth/user/wallet/addresses | Returns wallet deposit addresses related to user
[**get_deposit_withdraw_history**](MintMeApi.md#get_deposit_withdraw_history) | **GET** /dev/api/v2/auth/user/wallet/history | Returns wallet deposit/withdraw history related to user
[**get_finished_orders**](MintMeApi.md#get_finished_orders) | **GET** /dev/api/v2/auth/orders/finished | Returns finished orders of a market
[**get_market**](MintMeApi.md#get_market) | **GET** /dev/api/v2/auth/markets/{base}/{quote} | Returns market info
[**get_markets**](MintMeApi.md#get_markets) | **GET** /dev/api/v2/auth/markets | Returns markets info
[**get_order_book**](MintMeApi.md#get_order_book) | **GET** /dev/api/v2/open/orderbook/{base_quote} | Returns the order book for a given market pair; the full book by default
[**get_summary**](MintMeApi.md#get_summary) | **GET** /dev/api/v2/open/summary/ | Returns 24-hour data for markets with crypto or deployed tokens.
[**get_ticker**](MintMeApi.md#get_ticker) | **GET** /dev/api/v2/open/ticker/ | Returns 24-hour pricing and volume summary for market pairs with crypto and deployed tokens.
[**get_trades**](MintMeApi.md#get_trades) | **GET** /dev/api/v2/open/trades/{market_pair} | Returns all trades of the last 24 hours (at least the latest 100) for a given market pair.
[**get_user_active_orders**](MintMeApi.md#get_user_active_orders) | **GET** /dev/api/v2/auth/user/orders/active | Returns active orders related to user
[**get_user_finished_orders**](MintMeApi.md#get_user_finished_orders) | **GET** /dev/api/v2/auth/user/orders/finished | Returns finished orders related to user
[**get_web_socket_hash**](MintMeApi.md#get_web_socket_hash) | **GET** /dev/api/v2/auth/user/websocket/hash | Retrieve WebSocket hash
[**place_batch_orders**](MintMeApi.md#place_batch_orders) | **POST** /dev/api/v2/auth/user/orders/batch | Place batch orders on specific markets
[**place_order**](MintMeApi.md#place_order) | **POST** /dev/api/v2/auth/user/orders | Place an order on a specific market
[**withdraw**](MintMeApi.md#withdraw) | **POST** /dev/api/v2/auth/user/wallet/withdraw | Withdraw to specific address


# **cancel_batch_orders**
> List[CancelledOrder] cancel_batch_orders(cancel_batch_orders_request)

Remove multiple orders in batch

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.cancel_batch_orders_request import CancelBatchOrdersRequest
from mintme_api.models.cancelled_order import CancelledOrder
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    cancel_batch_orders_request = mintme_api.CancelBatchOrdersRequest() # CancelBatchOrdersRequest | JSON Payload: Remove multiple orders (Maximum allowed: 5)

    try:
        # Remove multiple orders in batch
        api_response = api_instance.cancel_batch_orders(cancel_batch_orders_request)
        print("The response of MintMeApi->cancel_batch_orders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->cancel_batch_orders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cancel_batch_orders_request** | [**CancelBatchOrdersRequest**](CancelBatchOrdersRequest.md)| JSON Payload: Remove multiple orders (Maximum allowed: 5) | 

### Return type

[**List[CancelledOrder]**](CancelledOrder.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Orders successfully removed. They are removed one by one: when one gets an error response, the ones before it stay removed. |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The account may not do this, or not now, for example because the request came too soon after the previous one |  -  |
**404** | Market or currency not found |  -  |
**500** | Processing failed, for example because the trading engine did not answer. An order may still have been placed or removed: check your orders before trying again. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cancel_order**
> CancelledOrder cancel_order(id, base, quote)

Remove order of specific market

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.cancelled_order import CancelledOrder
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    id = 56 # int | Order identifier
    base = 'base_example' # str | Base name
    quote = 'quote_example' # str | Quote name

    try:
        # Remove order of specific market
        api_response = api_instance.cancel_order(id, base, quote)
        print("The response of MintMeApi->cancel_order:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->cancel_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Order identifier | 
 **base** | **str**| Base name | 
 **quote** | **str**| Quote name | 

### Return type

[**CancelledOrder**](CancelledOrder.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Order successfully removed |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The account may not do this, or not now, for example because the request came too soon after the previous one |  -  |
**404** | Market or currency not found |  -  |
**500** | Processing failed, for example because the trading engine did not answer. An order may still have been placed or removed: check your orders before trying again. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_active_orders**
> List[Order] get_active_orders(base, quote, offset, limit, side)

Returns active orders of a market

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.order import Order
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    base = 'base_example' # str | Base name
    quote = 'quote_example' # str | Quote name
    offset = 56 # int | Results offset [>=0]
    limit = 56 # int | Results limit [1-101]
    side = 'side_example' # str | Order side (sell|buy)

    try:
        # Returns active orders of a market
        api_response = api_instance.get_active_orders(base, quote, offset, limit, side)
        print("The response of MintMeApi->get_active_orders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_active_orders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **base** | **str**| Base name | 
 **quote** | **str**| Quote name | 
 **offset** | **int**| Results offset [&gt;&#x3D;0] | 
 **limit** | **int**| Results limit [1-101] | 
 **side** | **str**| Order side (sell|buy) | 

### Return type

[**List[Order]**](Order.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns active orders of a market |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The account may not do this, or not now, for example because the request came too soon after the previous one |  -  |
**404** | Market or currency not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_assets**
> Dict[str, Asset] get_assets()

Returns detailed summary for each crypto or deployed token available on the exchange.

### Example


```python
import mintme_api
from mintme_api.models.asset import Asset
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)


# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)

    try:
        # Returns detailed summary for each crypto or deployed token available on the exchange.
        api_response = api_instance.get_assets()
        print("The response of MintMeApi->get_assets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_assets: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**Dict[str, Asset]**](Asset.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns detailed summary for each crypto or deployed token available on the exchange. Coins listed on CoinMarketCap have unified_cryptoasset_id (their CoinMarketCap id); tokens have contractAddress (same as token_address). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balances**
> Dict[str, BalanceResult] get_balances()

Returns wallet balances related to user

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.balance_result import BalanceResult
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)

    try:
        # Returns wallet balances related to user
        api_response = api_instance.get_balances()
        print("The response of MintMeApi->get_balances:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_balances: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**Dict[str, BalanceResult]**](BalanceResult.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns wallet balances related to user |  -  |
**401** | Missing or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_candles**
> List[List[CandleValue]] get_candles(market, interval, start=start, end=end, limit=limit)

Historical OHLCV candles, oldest first

GET /dev/api/v2/open/candles?market=MINTME_BTC&interval=1d&limit=5. Searches up to 1000 intervals from start or, if omitted, back from end. Intervals without trades are omitted.

### Example


```python
import mintme_api
from mintme_api.models.candle_value import CandleValue
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)


# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    market = 'MINTME_BTC' # str | BASE_QUOTE
    interval = 'interval_example' # str | 
    start = 56 # int | Inclusive open time in Unix seconds (optional)
    end = 56 # int | Inclusive open time in Unix seconds (default now) (optional)
    limit = 1000 # int | First N candles with start, latest N otherwise. Capped at 1000. (optional) (default to 1000)

    try:
        # Historical OHLCV candles, oldest first
        api_response = api_instance.get_candles(market, interval, start=start, end=end, limit=limit)
        print("The response of MintMeApi->get_candles:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_candles: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **market** | **str**| BASE_QUOTE | 
 **interval** | **str**|  | 
 **start** | **int**| Inclusive open time in Unix seconds | [optional] 
 **end** | **int**| Inclusive open time in Unix seconds (default now) | [optional] 
 **limit** | **int**| First N candles with start, latest N otherwise. Capped at 1000. | [optional] [default to 1000]

### Return type

**List[List[CandleValue]]**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | [open_time (Unix seconds), open, high, low, close, volume_base, volume_quote]. Prices and volumes are decimal strings. |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**404** | Market or currency not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_coin_gecko_historical_trades**
> CoinGeckoHistoricalTrades get_coin_gecko_historical_trades(ticker_id, type=type, limit=limit)

CoinGecko historical trades: the latest trades, split into buy and sell.

### Example


```python
import mintme_api
from mintme_api.models.coin_gecko_historical_trades import CoinGeckoHistoricalTrades
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)


# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    ticker_id = 'ticker_id_example' # str | Market pair, for example MINTME_USDT
    type = 'type_example' # str | buy or sell. Missing: both. (optional)
    limit = 56 # int | Maximum latest buys and sells [0-10000], 0: as many as possible. Missing: 100. Reads at most the latest 500 engine records within a short time budget. (optional)

    try:
        # CoinGecko historical trades: the latest trades, split into buy and sell.
        api_response = api_instance.get_coin_gecko_historical_trades(ticker_id, type=type, limit=limit)
        print("The response of MintMeApi->get_coin_gecko_historical_trades:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_coin_gecko_historical_trades: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ticker_id** | **str**| Market pair, for example MINTME_USDT | 
 **type** | **str**| buy or sell. Missing: both. | [optional] 
 **limit** | **int**| Maximum latest buys and sells [0-10000], 0: as many as possible. Missing: 100. Reads at most the latest 500 engine records within a short time budget. | [optional] 

### Return type

[**CoinGeckoHistoricalTrades**](CoinGeckoHistoricalTrades.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | buy and sell lists (the other list is empty when type is given); each trade has trade_id, price, base_volume, target_volume, trade_timestamp in milliseconds and type. |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**404** | Market or currency not found |  -  |
**503** | Temporarily unavailable; retry later |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_coin_gecko_order_book**
> CoinGeckoOrderBook get_coin_gecko_order_book(ticker_id, depth=depth)

CoinGecko order book: orders summed by price, best price first.

### Example


```python
import mintme_api
from mintme_api.models.coin_gecko_order_book import CoinGeckoOrderBook
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)


# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    ticker_id = 'ticker_id_example' # str | Market pair, for example MINTME_USDT
    depth = 56 # int | Total price levels, half on each side (100 gives 50 bids and 50 asks). 0 or missing: full order book. (optional)

    try:
        # CoinGecko order book: orders summed by price, best price first.
        api_response = api_instance.get_coin_gecko_order_book(ticker_id, depth=depth)
        print("The response of MintMeApi->get_coin_gecko_order_book:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_coin_gecko_order_book: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ticker_id** | **str**| Market pair, for example MINTME_USDT | 
 **depth** | **int**| Total price levels, half on each side (100 gives 50 bids and 50 asks). 0 or missing: full order book. | [optional] 

### Return type

[**CoinGeckoOrderBook**](CoinGeckoOrderBook.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | ticker_id, timestamp in milliseconds, bids and asks as [price, amount]. |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**404** | Market or currency not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_coin_gecko_pairs**
> List[CoinGeckoPair] get_coin_gecko_pairs()

CoinGecko pairs: the markets of the summary endpoint.

Every coin market first, then every token market traded in the last 30 days. Data may be up to 60 seconds old.

### Example


```python
import mintme_api
from mintme_api.models.coin_gecko_pair import CoinGeckoPair
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)


# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)

    try:
        # CoinGecko pairs: the markets of the summary endpoint.
        api_response = api_instance.get_coin_gecko_pairs()
        print("The response of MintMeApi->get_coin_gecko_pairs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_coin_gecko_pairs: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[CoinGeckoPair]**](CoinGeckoPair.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of pairs: ticker_id (BASE_TARGET, for example MINTME_USDT), base, target, pool_id. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_coin_gecko_tickers**
> List[CoinGeckoTicker] get_coin_gecko_tickers()

CoinGecko tickers: 24-hour data of the markets of the summary endpoint.

Every coin market first, then every token market traded in the last 30 days. base_volume is in the base currency, target_volume in the target currency. Data may be up to 60 seconds old.

### Example


```python
import mintme_api
from mintme_api.models.coin_gecko_ticker import CoinGeckoTicker
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)


# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)

    try:
        # CoinGecko tickers: 24-hour data of the markets of the summary endpoint.
        api_response = api_instance.get_coin_gecko_tickers()
        print("The response of MintMeApi->get_coin_gecko_tickers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_coin_gecko_tickers: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[CoinGeckoTicker]**](CoinGeckoTicker.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of tickers: ticker_id, base_currency, target_currency, pool_id, last_price, base_volume, target_volume, bid, ask, high, low. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_currencies**
> List[Currency] get_currencies(offset, limit)

Returns deployed mintme currencies, eth and bnb tokens list

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.currency import Currency
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    offset = 56 # int | Results offset [>=0]
    limit = 56 # int | Results limit [1-500]

    try:
        # Returns deployed mintme currencies, eth and bnb tokens list
        api_response = api_instance.get_currencies(offset, limit)
        print("The response of MintMeApi->get_currencies:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_currencies: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Results offset [&gt;&#x3D;0] | 
 **limit** | **int**| Results limit [1-500] | 

### Return type

[**List[Currency]**](Currency.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns deployed mintme currencies, eth and bnb tokens list |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_currency**
> Currency get_currency(name)

Returns tokens info

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.currency import Currency
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    name = 'name_example' # str | Currency name

    try:
        # Returns tokens info
        api_response = api_instance.get_currency(name)
        print("The response of MintMeApi->get_currency:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_currency: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Currency name | 

### Return type

[**Currency**](Currency.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns tokens info |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | Market or currency not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_deposit_addresses**
> Dict[str, str] get_deposit_addresses()

Returns wallet deposit addresses related to user

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)

    try:
        # Returns wallet deposit addresses related to user
        api_response = api_instance.get_deposit_addresses()
        print("The response of MintMeApi->get_deposit_addresses:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_deposit_addresses: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**Dict[str, str]**

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns wallet deposit addresses related to user |  -  |
**401** | Missing or invalid credentials, or the account needs a phone number first |  -  |
**503** | Temporarily unavailable; retry later |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_deposit_withdraw_history**
> List[Transaction] get_deposit_withdraw_history(offset, limit)

Returns wallet deposit/withdraw history related to user

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.transaction import Transaction
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    offset = 56 # int | Results offset [>=0]
    limit = 56 # int | Results limit [1-101]

    try:
        # Returns wallet deposit/withdraw history related to user
        api_response = api_instance.get_deposit_withdraw_history(offset, limit)
        print("The response of MintMeApi->get_deposit_withdraw_history:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_deposit_withdraw_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Results offset [&gt;&#x3D;0] | 
 **limit** | **int**| Results limit [1-101] | 

### Return type

[**List[Transaction]**](Transaction.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns wallet deposit/withdraw history related to user |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_finished_orders**
> List[Order] get_finished_orders(base, quote, limit, last_id=last_id)

Returns finished orders of a market

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.order import Order
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    base = 'base_example' # str | Base name
    quote = 'quote_example' # str | Quote name
    limit = 56 # int | Results limit [1-500]
    last_id = 0 # int | Identifier of last order [>=0] (optional) (default to 0)

    try:
        # Returns finished orders of a market
        api_response = api_instance.get_finished_orders(base, quote, limit, last_id=last_id)
        print("The response of MintMeApi->get_finished_orders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_finished_orders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **base** | **str**| Base name | 
 **quote** | **str**| Quote name | 
 **limit** | **int**| Results limit [1-500] | 
 **last_id** | **int**| Identifier of last order [&gt;&#x3D;0] | [optional] [default to 0]

### Return type

[**List[Order]**](Order.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns finished orders of a market |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | Market or currency not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_market**
> MarketStatusDetails get_market(base, quote, interval=interval)

Returns market info

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.market_status_details import MarketStatusDetails
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    base = 'base_example' # str | Base name
    quote = 'quote_example' # str | Quote name
    interval = '1d' # str | Interval to be shown (optional) (default to '1d')

    try:
        # Returns market info
        api_response = api_instance.get_market(base, quote, interval=interval)
        print("The response of MintMeApi->get_market:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_market: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **base** | **str**| Base name | 
 **quote** | **str**| Quote name | 
 **interval** | **str**| Interval to be shown | [optional] [default to &#39;1d&#39;]

### Return type

[**MarketStatusDetails**](MarketStatusDetails.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns markets info |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | Market or currency not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_markets**
> List[MarketStatus] get_markets(offset, limit)

Returns markets info

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.market_status import MarketStatus
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    offset = 56 # int | Results offset [>=0]
    limit = 56 # int | Results limit [1-500]

    try:
        # Returns markets info
        api_response = api_instance.get_markets(offset, limit)
        print("The response of MintMeApi->get_markets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_markets: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Results offset [&gt;&#x3D;0] | 
 **limit** | **int**| Results limit [1-500] | 

### Return type

[**List[MarketStatus]**](MarketStatus.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns markets info |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_order_book**
> OrderBook get_order_book(base_quote, depth=depth, level=level)

Returns the order book for a given market pair; the full book by default

### Example


```python
import mintme_api
from mintme_api.models.order_book import OrderBook
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)


# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    base_quote = 'MINTME_USDT' # str | Market pair (base_quote)
    depth = 56 # int | Order depth (how many price levels to show on each side [0-100]). 0 or missing: full order book. Ignored for levels 1 and 3. (optional)
    level = 56 # int | Level 1 – Only the best bid and ask. Level 2 – Orders summed by price, best price first. Level 3 – Complete order book, no aggregation. Missing: level 2. (optional)

    try:
        # Returns the order book for a given market pair; the full book by default
        api_response = api_instance.get_order_book(base_quote, depth=depth, level=level)
        print("The response of MintMeApi->get_order_book:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_order_book: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **base_quote** | **str**| Market pair (base_quote) | 
 **depth** | **int**| Order depth (how many price levels to show on each side [0-100]). 0 or missing: full order book. Ignored for levels 1 and 3. | [optional] 
 **level** | **int**| Level 1 – Only the best bid and ask. Level 2 – Orders summed by price, best price first. Level 3 – Complete order book, no aggregation. Missing: level 2. | [optional] 

### Return type

[**OrderBook**](OrderBook.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns bids and asks as [price, amount] arranged by best price (one row per price for levels 1 and 2), and timestamp in milliseconds. For level 1 bids and asks are each a single [price, amount], or empty. |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**404** | Market or currency not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_summary**
> List[MarketSummary] get_summary(offset=offset, limit=limit)

Returns 24-hour data for markets with crypto or deployed tokens.

Without offset and limit, returns in one response every coin market (MINTME_BTC, MINTME_USDT, ...) first, then every token market traded in the last 30 days. With offset or limit, pages through all markets. base_volume and quote_volume are 24-hour volumes in the base and quote currency. Data may be up to 60 seconds old.

### Example


```python
import mintme_api
from mintme_api.models.market_summary import MarketSummary
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)


# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    offset = 56 # int | Results offset [>=0]. Optional; with offset or limit, pages through all markets. (optional)
    limit = 56 # int | Results limit [>=1]. Optional; with offset or limit, pages through all markets. (optional)

    try:
        # Returns 24-hour data for markets with crypto or deployed tokens.
        api_response = api_instance.get_summary(offset=offset, limit=limit)
        print("The response of MintMeApi->get_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Results offset [&gt;&#x3D;0]. Optional; with offset or limit, pages through all markets. | [optional] 
 **limit** | **int**| Results limit [&gt;&#x3D;1]. Optional; with offset or limit, pages through all markets. | [optional] 

### Return type

[**List[MarketSummary]**](MarketSummary.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of markets: trading_pairs, type (spot), last_price, base_currency, quote_currency, lowest_ask, highest_bid, base_volume, quote_volume, price_change_percent_24h, highest_price_24h, lowest_price_24h. |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_ticker**
> Dict[str, Ticker] get_ticker(offset=offset, limit=limit)

Returns 24-hour pricing and volume summary for market pairs with crypto and deployed tokens.

Returns one object keyed by market name (for example MINTME_USDT). Without offset and limit: every coin market first, then every token market traded in the last 30 days; with offset or limit, pages through all markets. base_id and quote_id are CoinMarketCap ids and are present only for coins CoinMarketCap lists. Data may be up to 60 seconds old.

### Example


```python
import mintme_api
from mintme_api.models.ticker import Ticker
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)


# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    offset = 56 # int | Results offset [>=0]. Optional; with offset or limit, pages through all markets. (optional)
    limit = 56 # int | Results limit [>=1]. Optional; with offset or limit, pages through all markets. (optional)

    try:
        # Returns 24-hour pricing and volume summary for market pairs with crypto and deployed tokens.
        api_response = api_instance.get_ticker(offset=offset, limit=limit)
        print("The response of MintMeApi->get_ticker:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_ticker: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Results offset [&gt;&#x3D;0]. Optional; with offset or limit, pages through all markets. | [optional] 
 **limit** | **int**| Results limit [&gt;&#x3D;1]. Optional; with offset or limit, pages through all markets. | [optional] 

### Return type

[**Dict[str, Ticker]**](Ticker.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Object keyed by market name; each market has base_id and quote_id (CoinMarketCap ids, when known), last_price, base_volume, quote_volume and isFrozen. A page without markets is an empty array. |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_trades**
> List[Trade] get_trades(market_pair)

Returns all trades of the last 24 hours (at least the latest 100) for a given market pair.

### Example


```python
import mintme_api
from mintme_api.models.trade import Trade
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)


# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    market_pair = 'MINTME_USDT' # str | Market pair identifier

    try:
        # Returns all trades of the last 24 hours (at least the latest 100) for a given market pair.
        api_response = api_instance.get_trades(market_pair)
        print("The response of MintMeApi->get_trades:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_trades: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **market_pair** | **str**| Market pair identifier | 

### Return type

[**List[Trade]**](Trade.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns every trade of the last 24 hours, or the latest 100 trades when there are fewer in that period. timestamp is in milliseconds. |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**404** | Market or currency not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_user_active_orders**
> List[Order] get_user_active_orders(offset, limit)

Returns active orders related to user

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.order import Order
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    offset = 56 # int | Results offset [>=0]
    limit = 56 # int | Results limit [1-101]

    try:
        # Returns active orders related to user
        api_response = api_instance.get_user_active_orders(offset, limit)
        print("The response of MintMeApi->get_user_active_orders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_user_active_orders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Results offset [&gt;&#x3D;0] | 
 **limit** | **int**| Results limit [1-101] | 

### Return type

[**List[Order]**](Order.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns active orders related to user |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_user_finished_orders**
> List[UserDeal] get_user_finished_orders(offset, limit)

Returns finished orders related to user

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.user_deal import UserDeal
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    offset = 56 # int | Results offset [>=0]
    limit = 56 # int | Results limit [1-101]

    try:
        # Returns finished orders related to user
        api_response = api_instance.get_user_finished_orders(offset, limit)
        print("The response of MintMeApi->get_user_finished_orders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_user_finished_orders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Results offset [&gt;&#x3D;0] | 
 **limit** | **int**| Results limit [1-101] | 

### Return type

[**List[UserDeal]**](UserDeal.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns finished orders related to user |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_web_socket_hash**
> WebSocketHash get_web_socket_hash()

Retrieve WebSocket hash

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.web_socket_hash import WebSocketHash
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)

    try:
        # Retrieve WebSocket hash
        api_response = api_instance.get_web_socket_hash()
        print("The response of MintMeApi->get_web_socket_hash:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_web_socket_hash: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**WebSocketHash**](WebSocketHash.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Get or create a WebSocket hash for the authenticated user. |  -  |
**401** | Missing or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **place_batch_orders**
> List[OrderResult] place_batch_orders(place_batch_orders_request)

Place batch orders on specific markets

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.order_result import OrderResult
from mintme_api.models.place_batch_orders_request import PlaceBatchOrdersRequest
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    place_batch_orders_request = mintme_api.PlaceBatchOrdersRequest() # PlaceBatchOrdersRequest | JSON Payload: Place multiple orders (Maximum allowed: 5)

    try:
        # Place batch orders on specific markets
        api_response = api_instance.place_batch_orders(place_batch_orders_request)
        print("The response of MintMeApi->place_batch_orders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->place_batch_orders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **place_batch_orders_request** | [**PlaceBatchOrdersRequest**](PlaceBatchOrdersRequest.md)| JSON Payload: Place multiple orders (Maximum allowed: 5) | 

### Return type

[**List[OrderResult]**](OrderResult.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Results in the order of the request. Orders are placed one by one: when one gets an error response, the ones before it stay placed. |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The account may not do this, or not now, for example because the request came too soon after the previous one |  -  |
**404** | Market or currency not found |  -  |
**500** | Processing failed, for example because the trading engine did not answer. An order may still have been placed or removed: check your orders before trying again. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **place_order**
> OrderResult place_order(order_request)

Place an order on a specific market

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.order_request import OrderRequest
from mintme_api.models.order_result import OrderResult
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    order_request = mintme_api.OrderRequest() # OrderRequest | JSON Payload

    try:
        # Place an order on a specific market
        api_response = api_instance.place_order(order_request)
        print("The response of MintMeApi->place_order:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->place_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_request** | [**OrderRequest**](OrderRequest.md)| JSON Payload | 

### Return type

[**OrderResult**](OrderResult.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Result of the order |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The account may not do this, or not now, for example because the request came too soon after the previous one |  -  |
**404** | Market or currency not found |  -  |
**500** | Processing failed, for example because the trading engine did not answer. An order may still have been placed or removed: check your orders before trying again. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **withdraw**
> WithdrawResult withdraw(withdraw_request)

Withdraw to specific address

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.withdraw_request import WithdrawRequest
from mintme_api.models.withdraw_result import WithdrawResult
from mintme_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.mintme.com
# See configuration.py for a list of all supported configuration parameters.
configuration = mintme_api.Configuration(
    host = "https://www.mintme.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: OAuthToken
configuration = mintme_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: PrivateKey
configuration.api_key['PrivateKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PrivateKey'] = 'Bearer'

# Configure API key authorization: PublicKey
configuration.api_key['PublicKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['PublicKey'] = 'Bearer'

# Enter a context with an instance of the API client
with mintme_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = mintme_api.MintMeApi(api_client)
    withdraw_request = mintme_api.WithdrawRequest() # WithdrawRequest | 

    try:
        # Withdraw to specific address
        api_response = api_instance.withdraw(withdraw_request)
        print("The response of MintMeApi->withdraw:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->withdraw: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **withdraw_request** | [**WithdrawRequest**](WithdrawRequest.md)|  | 

### Return type

[**WithdrawResult**](WithdrawResult.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Withdrawal accepted and queued to be sent |  -  |
**200** | Nothing was withdrawn: the account needs a phone number first |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The account may not do this, or not now, for example because the request came too soon after the previous one |  -  |
**404** | Market or currency not found |  -  |
**502** | The wallet service did not answer; retry later |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

