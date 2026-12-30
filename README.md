# MintMe API for Python

[MintMe](https://www.mintme.com) is where anyone creates a coin or token for free, without writing code, launches it on
several blockchains and trades it with a community from day one. This library puts the whole exchange in your code:
live prices, order books, trades and candles without an account, and trading, balances and withdrawals with a free API
key. You can also create a token and run it from code: posts, shop, bounties, airdrops, votes, rewards and webhooks. Every request and answer is typed. It needs Python 3.11 or newer.

```sh
pip install mintme-api
```

## First price in five lines, no key needed

```python
from mintme_api import MintMeApi

mintme = MintMeApi()
ticker = mintme.get_ticker()
print("1 MINTME =", ticker["MINTME_USDT"].last_price, "USDT")
```

Also without a key: `get_order_book`, `get_trades`, `get_candles`, `get_summary`, `get_assets`, `get_market_rules`, `search_tokens`. Call `.to_dict()` on any
answer object to get plain Python values, for example `mintme.get_order_book("MINTME_USDT").to_dict()["bids"][0]`.

## Trade with an API key

Generate your keys in the [MintMe settings](https://www.mintme.com/settings).

```python
import os
from mintme_api import ApiClient, Configuration, MintMeApi, OrderRequest

keys = {"PublicKey": os.environ["MINTME_API_ID"], "PrivateKey": os.environ["MINTME_API_KEY"]}
mintme = MintMeApi(ApiClient(Configuration(api_key=keys)))

print(mintme.get_balances()["MINTME"].available, "MINTME ready to trade")

# Sell 1000 MINTME for 0.001 USDT each
order = mintme.place_order(OrderRequest(
    base="MINTME", quote="USDT", action="sell", amountInput="1000", priceInput="0.001",
    donationAmount="", marketPrice=False,
))
print(f"Order {order.order_id} placed" if order.result == 1 else order.message)
```

## Create your own token, free of charge

```python
from mintme_api import CreateTokenRequest

token = mintme.create_token(CreateTokenRequest(
    name="Moon Cats", description="The token of the Moon Cats community and its games.",
))
print("Your token is ready:", token.url)
```

Prices and amounts are strings, so no digit is ever lost. The [API documentation](https://www.mintme.com/dev/documentation/v2)
and the [list of methods](docs/MintMeApi.md) describe everything you can do.

## Generate the library again

[OpenAPI Generator](https://openapi-generator.tech) writes everything in `mintme_api` and `docs` from `openapi.json`, the
description of the API that MintMe publishes at https://www.mintme.com/dev/documentation/v2.json. Update that file, then run:

```sh
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD:/local" openapitools/openapi-generator-cli:v7.29.0 generate -c /local/openapi-generator.yaml
```

Then raise the version in `pyproject.toml` and `openapi-generator.yaml`, and create a GitHub release with the same version, for example `v1.0.1`. It publishes the
library to PyPI by itself.

## Licence

[MIT](LICENSE)
