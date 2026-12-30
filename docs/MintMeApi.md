# mintme_api.MintMeApi

All URIs are relative to *https://www.mintme.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**accept_bounty_applicant**](MintMeApi.md#accept_bounty_applicant) | **POST** /dev/api/v2/auth/user/bounties/{id}/applicants/{personId}/accept | Accept an applicant without paying
[**add_post_comment**](MintMeApi.md#add_post_comment) | **POST** /dev/api/v2/auth/user/posts/{id}/comments | Write a comment or reply with an @mention
[**block_conversation_participant**](MintMeApi.md#block_conversation_participant) | **PUT** /dev/api/v2/auth/user/conversations/{id}/block | Block the other person in this conversation
[**buy_token_promotion**](MintMeApi.md#buy_token_promotion) | **POST** /dev/api/v2/auth/user/tokens/{name}/promotion | Pay for a promotion from your balance
[**cancel_batch_orders**](MintMeApi.md#cancel_batch_orders) | **DELETE** /dev/api/v2/auth/user/orders/batch | Remove multiple orders in batch
[**cancel_order**](MintMeApi.md#cancel_order) | **DELETE** /dev/api/v2/auth/user/orders/{id} | Remove order of specific market
[**cancel_reward_link**](MintMeApi.md#cancel_reward_link) | **DELETE** /dev/api/v2/auth/user/reward-links/{id} | Take back the tokens of an unclaimed reward
[**confirm_token_website**](MintMeApi.md#confirm_token_website) | **POST** /dev/api/v2/auth/user/tokens/{name}/website-confirmation | Check the file and save your website
[**create_airdrop**](MintMeApi.md#create_airdrop) | **POST** /dev/api/v2/auth/user/tokens/{name}/airdrop | Start an airdrop for your token
[**create_bounty**](MintMeApi.md#create_bounty) | **POST** /dev/api/v2/auth/user/tokens/{name}/bounties | Offer tokens for a task
[**create_contest**](MintMeApi.md#create_contest) | **POST** /dev/api/v2/auth/user/tokens/{name}/contests | Start or schedule a video contest for your token
[**create_product**](MintMeApi.md#create_product) | **POST** /dev/api/v2/auth/user/tokens/{name}/products | Add a product to your token shop
[**create_reward_link**](MintMeApi.md#create_reward_link) | **POST** /dev/api/v2/auth/user/reward-links | Reserve your tokens for the first person to claim a link
[**create_signup_bonus**](MintMeApi.md#create_signup_bonus) | **POST** /dev/api/v2/auth/user/tokens/{name}/signup-bonus | Give people tokens when they sign up through your link
[**create_token**](MintMeApi.md#create_token) | **POST** /dev/api/v2/auth/user/tokens | Create your own token
[**create_token_post**](MintMeApi.md#create_token_post) | **POST** /dev/api/v2/auth/user/tokens/{name}/posts | Publish a post on your token page
[**create_token_vote**](MintMeApi.md#create_token_vote) | **POST** /dev/api/v2/auth/user/tokens/{name}/votes | Ask your token holders a question
[**create_webhook**](MintMeApi.md#create_webhook) | **POST** /dev/api/v2/auth/user/webhooks | Create a webhook for a token you own
[**delete_bounty**](MintMeApi.md#delete_bounty) | **DELETE** /dev/api/v2/auth/user/bounties/{id} | Delete a bounty and recover the unused tokens
[**delete_post_comment**](MintMeApi.md#delete_post_comment) | **DELETE** /dev/api/v2/auth/user/comments/{id} | Delete your comment or any comment under your post
[**delete_product**](MintMeApi.md#delete_product) | **DELETE** /dev/api/v2/auth/user/products/{id} | Remove a product from your shop
[**delete_signup_bonus**](MintMeApi.md#delete_signup_bonus) | **DELETE** /dev/api/v2/auth/user/tokens/{name}/signup-bonus | Stop giving out the sign-up bonus and get the unused tokens back
[**delete_token_initial_orders**](MintMeApi.md#delete_token_initial_orders) | **DELETE** /dev/api/v2/auth/user/tokens/{name}/initial-orders | Cancel the remaining initial sell offers
[**delete_token_post**](MintMeApi.md#delete_token_post) | **DELETE** /dev/api/v2/auth/user/posts/{id} | Delete one of your posts and its comments
[**delete_token_vote**](MintMeApi.md#delete_token_vote) | **DELETE** /dev/api/v2/auth/user/votes/{id} | Delete a vote on your token
[**delete_webhook**](MintMeApi.md#delete_webhook) | **DELETE** /dev/api/v2/auth/user/webhooks/{id} | Delete a webhook
[**deliver_product_order**](MintMeApi.md#deliver_product_order) | **POST** /dev/api/v2/auth/user/products/{id}/orders/{orderId}/deliver | Mark an order as delivered and notify the buyer
[**deploy_token**](MintMeApi.md#deploy_token) | **POST** /dev/api/v2/auth/user/tokens/{name}/deployment | Launch your token from your balance or by mining
[**edit_bounty**](MintMeApi.md#edit_bounty) | **PATCH** /dev/api/v2/auth/user/bounties/{id} | Change only the bounty fields you send
[**edit_contest**](MintMeApi.md#edit_contest) | **PATCH** /dev/api/v2/auth/user/contests/{id} | Change the description or extend an open contest
[**edit_contest_entry**](MintMeApi.md#edit_contest_entry) | **PATCH** /dev/api/v2/auth/user/contests/{id}/entries/{entryId} | Hide or show an entry on the website
[**edit_post_comment**](MintMeApi.md#edit_post_comment) | **PATCH** /dev/api/v2/auth/user/comments/{id} | Replace the text of your own comment
[**edit_product**](MintMeApi.md#edit_product) | **PATCH** /dev/api/v2/auth/user/products/{id} | Change only the product fields you send
[**edit_token_post**](MintMeApi.md#edit_token_post) | **PATCH** /dev/api/v2/auth/user/posts/{id} | Change only the post fields you send
[**end_airdrop**](MintMeApi.md#end_airdrop) | **DELETE** /dev/api/v2/auth/user/tokens/{name}/airdrop | End your running airdrop
[**get_active_orders**](MintMeApi.md#get_active_orders) | **GET** /dev/api/v2/auth/orders/active | Returns active orders of a market
[**get_airdrop**](MintMeApi.md#get_airdrop) | **GET** /dev/api/v2/auth/user/tokens/{name}/airdrop | Check your running airdrop
[**get_assets**](MintMeApi.md#get_assets) | **GET** /dev/api/v2/open/assets/ | Returns detailed summary for each crypto or deployed token available on the exchange.
[**get_balances**](MintMeApi.md#get_balances) | **GET** /dev/api/v2/auth/user/wallet/balances | Returns wallet balances related to user
[**get_bounty**](MintMeApi.md#get_bounty) | **GET** /dev/api/v2/auth/user/bounties/{id} | Get one of your bounties
[**get_candles**](MintMeApi.md#get_candles) | **GET** /dev/api/v2/open/candles | Historical OHLCV candles, oldest first
[**get_coin_gecko_historical_trades**](MintMeApi.md#get_coin_gecko_historical_trades) | **GET** /dev/api/v2/open/coingecko/historical_trades | CoinGecko historical trades: the latest trades, split into buy and sell.
[**get_coin_gecko_order_book**](MintMeApi.md#get_coin_gecko_order_book) | **GET** /dev/api/v2/open/coingecko/orderbook | CoinGecko order book: orders summed by price, best price first.
[**get_coin_gecko_pairs**](MintMeApi.md#get_coin_gecko_pairs) | **GET** /dev/api/v2/open/coingecko/pairs | CoinGecko pairs: the markets of the summary endpoint.
[**get_coin_gecko_tickers**](MintMeApi.md#get_coin_gecko_tickers) | **GET** /dev/api/v2/open/coingecko/tickers | CoinGecko tickers: 24-hour data of the markets of the summary endpoint.
[**get_contest**](MintMeApi.md#get_contest) | **GET** /dev/api/v2/auth/user/contests/{id} | Read your contest, including hidden entries and the fee per prize
[**get_conversation_messages**](MintMeApi.md#get_conversation_messages) | **GET** /dev/api/v2/auth/user/conversations/{id}/messages | Read private messages without marking them as read
[**get_currencies**](MintMeApi.md#get_currencies) | **GET** /dev/api/v2/auth/currencies | Returns deployed mintme currencies, eth and bnb tokens list
[**get_currency**](MintMeApi.md#get_currency) | **GET** /dev/api/v2/auth/currencies/{name} | Returns tokens info
[**get_deposit_addresses**](MintMeApi.md#get_deposit_addresses) | **GET** /dev/api/v2/auth/user/wallet/addresses | Returns wallet deposit addresses related to user
[**get_deposit_withdraw_history**](MintMeApi.md#get_deposit_withdraw_history) | **GET** /dev/api/v2/auth/user/wallet/history | Returns wallet deposit/withdraw history related to user
[**get_discord_roles**](MintMeApi.md#get_discord_roles) | **GET** /dev/api/v2/auth/user/tokens/{name}/discord | List Discord roles and their minimum token balances
[**get_finished_orders**](MintMeApi.md#get_finished_orders) | **GET** /dev/api/v2/auth/orders/finished | Returns finished orders of a market
[**get_holdings**](MintMeApi.md#get_holdings) | **GET** /dev/api/v2/auth/user/holdings/{token} | Returns whether the signed-in user holds at least the given amount of a token
[**get_market**](MintMeApi.md#get_market) | **GET** /dev/api/v2/auth/markets/{base}/{quote} | Returns market info
[**get_market_rules**](MintMeApi.md#get_market_rules) | **GET** /dev/api/v2/open/markets/ | Returns the trading rules of markets: precision, minimum order, order types and fees.
[**get_markets**](MintMeApi.md#get_markets) | **GET** /dev/api/v2/auth/markets | Returns markets info
[**get_notification_settings**](MintMeApi.md#get_notification_settings) | **GET** /dev/api/v2/auth/user/notifications/settings | Get website and email preferences by notification kind
[**get_notifications**](MintMeApi.md#get_notifications) | **GET** /dev/api/v2/auth/user/notifications | List account notifications, newest first
[**get_order**](MintMeApi.md#get_order) | **GET** /dev/api/v2/auth/user/orders/{id} | Returns one order related to user, open or finished, with its status and filled amount
[**get_order_book**](MintMeApi.md#get_order_book) | **GET** /dev/api/v2/open/orderbook/{base_quote} | Returns the order book for a given market pair; the full book by default
[**get_own_token**](MintMeApi.md#get_own_token) | **GET** /dev/api/v2/auth/user/tokens/{name} | Read one of your token pages
[**get_product**](MintMeApi.md#get_product) | **GET** /dev/api/v2/auth/user/products/{id} | Get a product in your shop
[**get_promotion_history**](MintMeApi.md#get_promotion_history) | **GET** /dev/api/v2/auth/user/promotions | List your account&#39;s promotion history, newest first
[**get_public_token**](MintMeApi.md#get_public_token) | **GET** /dev/api/v2/open/tokens/{name} | Read a public token page
[**get_reward_link**](MintMeApi.md#get_reward_link) | **GET** /dev/api/v2/auth/user/reward-links/{id} | Check one of your rewards
[**get_signed_in_user**](MintMeApi.md#get_signed_in_user) | **GET** /dev/api/v2/auth/user/me | Returns the account of the signed-in user (Sign in with MintMe)
[**get_signup_bonus**](MintMeApi.md#get_signup_bonus) | **GET** /dev/api/v2/auth/user/tokens/{name}/signup-bonus | See the sign-up link and how many places are left
[**get_summary**](MintMeApi.md#get_summary) | **GET** /dev/api/v2/open/summary/ | Returns 24-hour data for markets with crypto or deployed tokens.
[**get_ticker**](MintMeApi.md#get_ticker) | **GET** /dev/api/v2/open/ticker/ | Returns 24-hour pricing and volume summary for market pairs with crypto and deployed tokens.
[**get_token_deployment**](MintMeApi.md#get_token_deployment) | **GET** /dev/api/v2/auth/user/tokens/{name}/deployment | Check a launch or see the launch choices
[**get_token_deployment_mining**](MintMeApi.md#get_token_deployment_mining) | **GET** /dev/api/v2/auth/user/tokens/{name}/deployment/mining | Mine a free launch on the MintMe blockchain
[**get_token_holders**](MintMeApi.md#get_token_holders) | **GET** /dev/api/v2/auth/user/tokens/{name}/holders | List the holders of your token
[**get_token_post**](MintMeApi.md#get_token_post) | **GET** /dev/api/v2/auth/user/posts/{id} | Read one of your posts
[**get_token_promotion**](MintMeApi.md#get_token_promotion) | **GET** /dev/api/v2/auth/user/tokens/{name}/promotion | Check your token&#39;s promotion and prices
[**get_token_sales**](MintMeApi.md#get_token_sales) | **GET** /dev/api/v2/auth/user/tokens/{name}/sales | Read your sales and purchases of a token you own
[**get_token_vote**](MintMeApi.md#get_token_vote) | **GET** /dev/api/v2/auth/user/votes/{id} | Read a vote and the result for each answer
[**get_token_website_file**](MintMeApi.md#get_token_website_file) | **GET** /dev/api/v2/auth/user/tokens/{name}/website-confirmation | Get the file to confirm your website
[**get_trades**](MintMeApi.md#get_trades) | **GET** /dev/api/v2/open/trades/{market_pair} | Returns all trades of the last 24 hours (at least the latest 100) for a given market pair.
[**get_user_active_orders**](MintMeApi.md#get_user_active_orders) | **GET** /dev/api/v2/auth/user/orders/active | Returns active orders related to user
[**get_user_finished_orders**](MintMeApi.md#get_user_finished_orders) | **GET** /dev/api/v2/auth/user/orders/finished | Returns executed trades of the user
[**get_web_socket_hash**](MintMeApi.md#get_web_socket_hash) | **GET** /dev/api/v2/auth/user/websocket/hash | Retrieve WebSocket hash
[**get_webhooks**](MintMeApi.md#get_webhooks) | **GET** /dev/api/v2/auth/user/webhooks | List webhooks of your tokens
[**like_comment**](MintMeApi.md#like_comment) | **PUT** /dev/api/v2/auth/user/comments/{id}/like | Like a comment once, even if repeated
[**like_post**](MintMeApi.md#like_post) | **PUT** /dev/api/v2/auth/user/posts/{id}/like | Like a post once, even if repeated
[**list_bounties**](MintMeApi.md#list_bounties) | **GET** /dev/api/v2/auth/user/tokens/{name}/bounties | List the active bounties of your token
[**list_bounty_applicants**](MintMeApi.md#list_bounty_applicants) | **GET** /dev/api/v2/auth/user/bounties/{id}/applicants | List applications for your bounty
[**list_contests**](MintMeApi.md#list_contests) | **GET** /dev/api/v2/auth/user/tokens/{name}/contests | List your token&#39;s video contests, latest end first
[**list_conversations**](MintMeApi.md#list_conversations) | **GET** /dev/api/v2/auth/user/conversations | List your private conversations
[**list_own_tokens**](MintMeApi.md#list_own_tokens) | **GET** /dev/api/v2/auth/user/tokens | List your tokens, including those not yet on a blockchain
[**list_post_comments**](MintMeApi.md#list_post_comments) | **GET** /dev/api/v2/auth/user/posts/{id}/comments | Read comments on a visible post
[**list_product_orders**](MintMeApi.md#list_product_orders) | **GET** /dev/api/v2/auth/user/products/{id}/orders | List the orders of your product
[**list_products**](MintMeApi.md#list_products) | **GET** /dev/api/v2/auth/user/tokens/{name}/products | List the active products of your token
[**list_reward_links**](MintMeApi.md#list_reward_links) | **GET** /dev/api/v2/auth/user/reward-links | List your rewards
[**list_token_posts**](MintMeApi.md#list_token_posts) | **GET** /dev/api/v2/auth/user/tokens/{name}/posts | List your token&#39;s posts, newest first
[**list_token_votes**](MintMeApi.md#list_token_votes) | **GET** /dev/api/v2/auth/user/tokens/{name}/votes | List votes on a token you own
[**mark_conversation_read**](MintMeApi.md#mark_conversation_read) | **POST** /dev/api/v2/auth/user/conversations/{id}/read | Mark all messages in a conversation as read
[**mark_notifications_read**](MintMeApi.md#mark_notifications_read) | **POST** /dev/api/v2/auth/user/notifications/read | Mark all notifications as read on the website and in the API
[**pay_bounty_applicant**](MintMeApi.md#pay_bounty_applicant) | **POST** /dev/api/v2/auth/user/bounties/{id}/applicants/{personId}/pay | Pay an accepted participant for finished work
[**pay_contest**](MintMeApi.md#pay_contest) | **POST** /dev/api/v2/auth/user/contests/{id}/payout | Pay winners once after the deadline and recover unused tokens
[**place_batch_orders**](MintMeApi.md#place_batch_orders) | **POST** /dev/api/v2/auth/user/orders/batch | Place batch orders on specific markets
[**place_order**](MintMeApi.md#place_order) | **POST** /dev/api/v2/auth/user/orders | Place an order on a specific market
[**place_token_initial_orders**](MintMeApi.md#place_token_initial_orders) | **POST** /dev/api/v2/auth/user/tokens/{name}/initial-orders | Place the first sell offers
[**refund_product_order**](MintMeApi.md#refund_product_order) | **POST** /dev/api/v2/auth/user/products/{id}/orders/{orderId}/refund | Return the purchase price to the buyer
[**remove_bounty_applicant**](MintMeApi.md#remove_bounty_applicant) | **DELETE** /dev/api/v2/auth/user/bounties/{id}/applicants/{personId} | Refuse an application or free an unpaid place
[**remove_discord_role_limit**](MintMeApi.md#remove_discord_role_limit) | **DELETE** /dev/api/v2/auth/user/tokens/{name}/discord/roles/{roleId} | Remove a balance limit without deleting the Discord role
[**search_tokens**](MintMeApi.md#search_tokens) | **GET** /dev/api/v2/open/tokens | Find public tokens by the beginning of their name
[**send_conversation_message**](MintMeApi.md#send_conversation_message) | **POST** /dev/api/v2/auth/user/conversations/{id}/messages | Send a message in an existing conversation
[**set_discord_role_limit**](MintMeApi.md#set_discord_role_limit) | **PUT** /dev/api/v2/auth/user/tokens/{name}/discord/roles/{roleId} | Set or change the minimum balance for a Discord role
[**unblock_conversation_participant**](MintMeApi.md#unblock_conversation_participant) | **DELETE** /dev/api/v2/auth/user/conversations/{id}/block | Unblock the other person in this conversation
[**unlike_comment**](MintMeApi.md#unlike_comment) | **DELETE** /dev/api/v2/auth/user/comments/{id}/like | Remove your like from a comment
[**unlike_post**](MintMeApi.md#unlike_post) | **DELETE** /dev/api/v2/auth/user/posts/{id}/like | Remove your like from a post
[**update_notification_settings**](MintMeApi.md#update_notification_settings) | **PATCH** /dev/api/v2/auth/user/notifications/settings | Change website or email preferences
[**update_own_token**](MintMeApi.md#update_own_token) | **PATCH** /dev/api/v2/auth/user/tokens/{name} | Edit your token page
[**upload_token_image**](MintMeApi.md#upload_token_image) | **POST** /dev/api/v2/auth/user/tokens/{name}/images | Upload a logo, cover or post image for your token
[**withdraw**](MintMeApi.md#withdraw) | **POST** /dev/api/v2/auth/user/wallet/withdraw | Withdraw to specific address


# **accept_bounty_applicant**
> accept_bounty_applicant(id, person_id)

Accept an applicant without paying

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
    id = 56 # int | Bounty ID
    person_id = 56 # int | ID from the applicant list for this bounty

    try:
        # Accept an applicant without paying
        api_instance.accept_bounty_applicant(id, person_id)
    except Exception as e:
        print("Exception when calling MintMeApi->accept_bounty_applicant: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Bounty ID | 
 **person_id** | **int**| ID from the applicant list for this bounty | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Accepted. Filling the last place discards the remaining applications. |  -  |
**400** | REWARD_UNAVAILABLE: the reserve could not be verified. Contact support before trying again. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | You used a visitor token from Sign in with MintMe or the account is in view-only mode (ACCESS_DENIED). |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the bounty is missing (BOUNTY_NOT_FOUND) or finished and cannot be edited (REWARD_UNAVAILABLE), or the application was not found for this bounty (APPLICANT_NOT_FOUND). |  -  |
**409** | Application is not pending or no place is free (INVALID_APPLICANT_STATE) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **add_post_comment**
> PostComment add_post_comment(id, comment_input)

Write a comment or reply with an @mention

The site's minimum token balance, daily comment limit and rewards apply. Mention people by nickname to notify them.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.comment_input import CommentInput
from mintme_api.models.post_comment import PostComment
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
    id = 56 # int | Post ID
    comment_input = mintme_api.CommentInput() # CommentInput | 

    try:
        # Write a comment or reply with an @mention
        api_response = api_instance.add_post_comment(id, comment_input)
        print("The response of MintMeApi->add_post_comment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->add_post_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Post ID | 
 **comment_input** | [**CommentInput**](CommentInput.md)|  | 

### Return type

[**PostComment**](PostComment.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Comment created |  -  |
**400** | Missing content or invalid content or id (MISSING_PARAMETER, INVALID_PARAMETER) |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | ACCESS_DENIED, INSUFFICIENT_BALANCE (message gives minimum), or COMMENT_LIMIT_REACHED |  -  |
**404** | Post not found (POST_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **block_conversation_participant**
> block_conversation_participant(id)

Block the other person in this conversation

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
    id = 56 # int | Conversation ID

    try:
        # Block the other person in this conversation
        api_instance.block_conversation_participant(id)
    except Exception as e:
        print("Exception when calling MintMeApi->block_conversation_participant: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Conversation ID | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The other person is blocked, even if already blocked |  -  |
**400** | Missing or invalid parameter (MISSING_PARAMETER or INVALID_PARAMETER). id must be positive, after must be zero or higher, and body must contain non-whitespace text of at most 1000 characters. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | View-only sessions cannot change conversations |  -  |
**404** | Conversation does not exist or you are not a participant |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **buy_token_promotion**
> BuyTokenPromotion201Response buy_token_promotion(name, buy_token_promotion_request)

Pay for a promotion from your balance

Use either kind of API key, not a visitor sign-in token. You pay the current price once. You cannot extend a running promotion.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.buy_token_promotion201_response import BuyTokenPromotion201Response
from mintme_api.models.buy_token_promotion_request import BuyTokenPromotionRequest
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
    name = 'name_example' # str | Token name with spaces encoded as %20 or dashes
    buy_token_promotion_request = mintme_api.BuyTokenPromotionRequest() # BuyTokenPromotionRequest | 

    try:
        # Pay for a promotion from your balance
        api_response = api_instance.buy_token_promotion(name, buy_token_promotion_request)
        print("The response of MintMeApi->buy_token_promotion:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->buy_token_promotion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Token name with spaces encoded as %20 or dashes | 
 **buy_token_promotion_request** | [**BuyTokenPromotionRequest**](BuyTokenPromotionRequest.md)|  | 

### Return type

[**BuyTokenPromotion201Response**](BuyTokenPromotion201Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Promotion started |  -  |
**400** | Missing field (MISSING_PARAMETER), unknown duration (INVALID_PARAMETER), unsupported coin (CURRENCY_NOT_FOUND), or insufficient balance (INSUFFICIENT_BALANCE) with price and currency |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | View only or promotion not allowed (ACCESS_DENIED) |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND) |  -  |
**409** | A promotion is running (PROMOTION_ACTIVE) or the balance is busy (NOT_PROCESSED) |  -  |
**503** | Price or balance unavailable, or payment rejected (NOT_PROCESSED). If payment could not be confirmed (EXECUTION_UNKNOWN), check the promotion and balance before retrying. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cancel_batch_orders**
> List[BatchCancelResult] cancel_batch_orders(cancel_batch_orders_request)

Remove multiple orders in batch

Wait at least 1 second between requests to place or cancel orders, even when switching between the two. A batch of up to 5 orders counts as one request. If you send a request too soon, the API returns 403 with errorCode TOO_MANY_REQUESTS. Wait 1 second and try again.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.batch_cancel_result import BatchCancelResult
from mintme_api.models.cancel_batch_orders_request import CancelBatchOrdersRequest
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

[**List[BatchCancelResult]**](BatchCancelResult.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | One result per order, in the order of the request. A failed cancellation does not stop the next ones, so check success of every result. |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The account may not do this, or not now, for example because the request came too soon after the previous one |  -  |
**500** | Processing failed, for example because the trading engine did not answer. Unless errorCode gives another reason, an order may still have been placed or removed: check your orders before trying again. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cancel_order**
> CancelledOrder cancel_order(id, base, quote)

Remove order of specific market

Wait at least 1 second between requests to place or cancel orders, even when switching between the two. A batch of up to 5 orders counts as one request. If you send a request too soon, the API returns 403 with errorCode TOO_MANY_REQUESTS. Wait 1 second and try again.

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
**500** | Processing failed, for example because the trading engine did not answer. Unless errorCode gives another reason, an order may still have been placed or removed: check your orders before trying again. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cancel_reward_link**
> RewardLink cancel_reward_link(id)

Take back the tokens of an unclaimed reward

Example: DELETE /dev/api/v2/auth/user/reward-links/17. The tokens go back to your available balance and the link stops working. Repeating the request is safe: it never returns the tokens twice and gives the same answer. While the token is blocked, nothing can be taken back.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.reward_link import RewardLink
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
    id = 17 # int | 

    try:
        # Take back the tokens of an unclaimed reward
        api_response = api_instance.cancel_reward_link(id)
        print("The response of MintMeApi->cancel_reward_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->cancel_reward_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**RewardLink**](RewardLink.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Tokens returned. Same fields as creation, with status cancelled |  -  |
**400** | Reservation rejected or refunded |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | Reward not found |  -  |
**409** | Already claimed, or the token is blocked |  -  |
**503** | Not finished. Repeat this DELETE later. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **confirm_token_website**
> ConfirmTokenWebsite200Response confirm_token_website(name, confirm_token_website_request)

Check the file and save your website

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.confirm_token_website200_response import ConfirmTokenWebsite200Response
from mintme_api.models.confirm_token_website_request import ConfirmTokenWebsiteRequest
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
    name = 'Moon-Cats' # str | Use dashes or %20 for spaces
    confirm_token_website_request = mintme_api.ConfirmTokenWebsiteRequest() # ConfirmTokenWebsiteRequest | 

    try:
        # Check the file and save your website
        api_response = api_instance.confirm_token_website(name, confirm_token_website_request)
        print("The response of MintMeApi->confirm_token_website:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->confirm_token_website: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Use dashes or %20 for spaces | 
 **confirm_token_website_request** | [**ConfirmTokenWebsiteRequest**](ConfirmTokenWebsiteRequest.md)|  | 

### Return type

[**ConfirmTokenWebsite200Response**](ConfirmTokenWebsite200Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Website saved or removed |  -  |
**400** | Missing or invalid URL, missing file or wrong content |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The token is blocked, the account is in view-only mode, or you used a visitor token from Sign in with MintMe. |  -  |
**404** | You do not own a token with this name |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_airdrop**
> Airdrop create_airdrop(name, create_airdrop_request)

Start an airdrop for your token

Either kind of API key works. Allow at least 0.0001 tokens per person and keep another half reward available for referrals. The site returns unused tokens when the airdrop ends.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.airdrop import Airdrop
from mintme_api.models.create_airdrop_request import CreateAirdropRequest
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
    name = 'Moon-Cats' # str | Your token name. Use dashes or %20 for spaces.
    create_airdrop_request = mintme_api.CreateAirdropRequest() # CreateAirdropRequest | 

    try:
        # Start an airdrop for your token
        api_response = api_instance.create_airdrop(name, create_airdrop_request)
        print("The response of MintMeApi->create_airdrop:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->create_airdrop: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Your token name. Use dashes or %20 for spaces. | 
 **create_airdrop_request** | [**CreateAirdropRequest**](CreateAirdropRequest.md)|  | 

### Return type

[**Airdrop**](Airdrop.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | New airdrop with the saved end time |  -  |
**400** | Check parameter for the field to correct. MISSING_PARAMETER, INVALID_PARAMETER (including participant limits, unknown tasks or bad links), AMOUNT_TOO_SMALL, AIRDROP_REWARD_TOO_SMALL or INSUFFICIENT_BALANCE. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | ACCESS_DENIED: view only or blocked token |  -  |
**404** | TOKEN_NOT_FOUND: not your token |  -  |
**409** | AIRDROP_ALREADY_ACTIVE: end the running airdrop first |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_bounty**
> Bounty create_bounty(name, bounty_fields)

Offer tokens for a task

Reserves the price times the number of people. Share the returned URL so people can apply on the website. Both kinds of API key work.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.bounty import Bounty
from mintme_api.models.bounty_fields import BountyFields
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
    name = 'name_example' # str | Token name with dashes or encoded spaces
    bounty_fields = mintme_api.BountyFields() # BountyFields | 

    try:
        # Offer tokens for a task
        api_response = api_instance.create_bounty(name, bounty_fields)
        print("The response of MintMeApi->create_bounty:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->create_bounty: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Token name with dashes or encoded spaces | 
 **bounty_fields** | [**BountyFields**](BountyFields.md)|  | 

### Return type

[**Bounty**](Bounty.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Bounty and its website address |  -  |
**400** | MISSING_PARAMETER or INVALID_PARAMETER names the field. INSUFFICIENT_BALANCE means the reserve cannot be funded. For REWARD_UNAVAILABLE contact support before trying again. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | You used a visitor token from Sign in with MintMe, the account is in view-only mode (ACCESS_DENIED), or the token has too many active bounties (REWARD_LIMIT_REACHED). |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the bounty is missing (BOUNTY_NOT_FOUND) or finished and cannot be edited (REWARD_UNAVAILABLE), or the application was not found for this bounty (APPLICANT_NOT_FOUND). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_contest**
> ContestDetails create_contest(name, create_contest_request)

Start or schedule a video contest for your token

The full prize pool is reserved now. Supply at least one place or participation prize. Use positive token amounts with up to four decimal places. People enter and give hearts on the website.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.contest_details import ContestDetails
from mintme_api.models.create_contest_request import CreateContestRequest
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
    name = 'name_example' # str | Use dashes or URL-encode spaces
    create_contest_request = mintme_api.CreateContestRequest() # CreateContestRequest | 

    try:
        # Start or schedule a video contest for your token
        api_response = api_instance.create_contest(name, create_contest_request)
        print("The response of MintMeApi->create_contest:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->create_contest: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Use dashes or URL-encode spaces | 
 **create_contest_request** | [**CreateContestRequest**](CreateContestRequest.md)|  | 

### Return type

[**ContestDetails**](ContestDetails.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Contest created and pool reserved |  -  |
**400** | INVALID_PARAMETER, INSUFFICIENT_BALANCE for the pool or TOO_MANY_REQUESTS while the balance is busy |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Use both API key headers or an OAuth token from client_credentials. Visitor sign-in cannot access contests. View-only sessions cannot make changes. While your token is blocked, you can read contests but cannot create or edit them, hide or show entries, or pay winners. |  -  |
**404** | Token missing or not yours (TOKEN_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_product**
> ShopProduct create_product(name, shop_fields)

Add a product to your token shop

Share the returned URL with buyers. They pay on the website. Both kinds of API key work.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.shop_fields import ShopFields
from mintme_api.models.shop_product import ShopProduct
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
    name = 'name_example' # str | Token name with dashes or encoded spaces
    shop_fields = mintme_api.ShopFields() # ShopFields | 

    try:
        # Add a product to your token shop
        api_response = api_instance.create_product(name, shop_fields)
        print("The response of MintMeApi->create_product:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->create_product: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Token name with dashes or encoded spaces | 
 **shop_fields** | [**ShopFields**](ShopFields.md)|  | 

### Return type

[**ShopProduct**](ShopProduct.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Product and its address |  -  |
**400** | MISSING_PARAMETER or INVALID_PARAMETER. Check parameter for the field name. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | View only (ACCESS_DENIED) or too many active products (REWARD_LIMIT_REACHED) |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the product is missing (PRODUCT_NOT_FOUND) or finished (REWARD_UNAVAILABLE), or the order does not belong to this product (ORDER_NOT_FOUND). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_reward_link**
> RewardLink create_reward_link(create_reward_link_request)

Reserve your tokens for the first person to claim a link

Each POST without a reference reserves a new reward. To retry safely after a lost reply, send a unique reference from the start and reuse it. On 503, use GET if an id is returned. Otherwise retry with the same reference. Share only active links.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.create_reward_link_request import CreateRewardLinkRequest
from mintme_api.models.reward_link import RewardLink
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
    create_reward_link_request = mintme_api.CreateRewardLinkRequest() # CreateRewardLinkRequest | 

    try:
        # Reserve your tokens for the first person to claim a link
        api_response = api_instance.create_reward_link(create_reward_link_request)
        print("The response of MintMeApi->create_reward_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->create_reward_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_reward_link_request** | [**CreateRewardLinkRequest**](CreateRewardLinkRequest.md)|  | 

### Return type

[**RewardLink**](RewardLink.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Tokens reserved |  -  |
**200** | Existing reward for this token and reference, same fields as 201 |  -  |
**400** | Invalid amount or reference, insufficient available balance, or payment refunded |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND) |  -  |
**409** | This reference already has a different amount (REWARD_REFERENCE_CONFLICT) |  -  |
**503** | Reservation not confirmed |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_signup_bonus**
> SignupBonus create_signup_bonus(name, create_signup_bonus_request)

Give people tokens when they sign up through your link

One link per token. Each new account gets an equal share after verification. The share is rounded down to four decimal places and must be at least 0.0001. Only the sum of those shares is reserved. If you later deploy as a Liquidity Token, you pay for the tokens you gave away. Both kinds of API key work.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.create_signup_bonus_request import CreateSignupBonusRequest
from mintme_api.models.signup_bonus import SignupBonus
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
    name = 'Moon-Cats' # str | Your token name, with spaces or dashes
    create_signup_bonus_request = mintme_api.CreateSignupBonusRequest() # CreateSignupBonusRequest | 

    try:
        # Give people tokens when they sign up through your link
        api_response = api_instance.create_signup_bonus(name, create_signup_bonus_request)
        print("The response of MintMeApi->create_signup_bonus:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->create_signup_bonus: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Your token name, with spaces or dashes | 
 **create_signup_bonus_request** | [**CreateSignupBonusRequest**](CreateSignupBonusRequest.md)|  | 

### Return type

[**SignupBonus**](SignupBonus.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Link created and tokens reserved |  -  |
**400** | Missing or invalid field (MISSING_PARAMETER, INVALID_PARAMETER), total below the minimum (AMOUNT_TOO_SMALL), not enough tokens (INSUFFICIENT_BALANCE) or too few tokens per person (SIGNUP_BONUS_TOO_SMALL) |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | A visitor token from \&quot;Sign in with MintMe\&quot; cannot change a sign-up link. View-only sessions get \&quot;View only\&quot; and blocked tokens get \&quot;Access Forbidden\&quot; (both ACCESS_DENIED). |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND) |  -  |
**409** | This token already has a sign-up link (SIGNUP_BONUS_EXISTS) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_token**
> CreatedToken create_token(create_token_request)

Create your own token

Creates a token of your account, free of charge, with its own page. It works like the token form on the site and has the same rules.<br>The description also becomes the first post of the token, shortened to 1,000 characters if needed. It does not count towards your daily posts. List, edit or delete it with the User Posts endpoints. Changing the description later does not change the post.<br>The token is not on a blockchain yet. Use GET and POST /dev/api/v2/auth/user/tokens/{name}/deployment or the token page to launch it. Its market opens for API trading after deployment.<br>The number of tokens of one account is limited, like on the site.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.create_token_request import CreateTokenRequest
from mintme_api.models.created_token import CreatedToken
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
    create_token_request = mintme_api.CreateTokenRequest() # CreateTokenRequest | JSON Payload

    try:
        # Create your own token
        api_response = api_instance.create_token(create_token_request)
        print("The response of MintMeApi->create_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->create_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_token_request** | [**CreateTokenRequest**](CreateTokenRequest.md)| JSON Payload | 

### Return type

[**CreatedToken**](CreatedToken.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Returns the new token |  -  |
**400** | Missing or wrong name or description |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The account cannot create a token now |  -  |
**503** | The token was not created because a service is unavailable. Try again later. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_token_post**
> TokenPost create_token_post(name, token_post_fields)

Publish a post on your token page

Omit settings for a public post without rewards. The daily limit is shared with the website. A low balance does not prevent publication: check warning in the response.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.token_post import TokenPost
from mintme_api.models.token_post_fields import TokenPostFields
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
    name = 'name_example' # str | Token name with spaces or dashes
    token_post_fields = mintme_api.TokenPostFields() # TokenPostFields | 

    try:
        # Publish a post on your token page
        api_response = api_instance.create_token_post(name, token_post_fields)
        print("The response of MintMeApi->create_token_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->create_token_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Token name with spaces or dashes | 
 **token_post_fields** | [**TokenPostFields**](TokenPostFields.md)|  | 

### Return type

[**TokenPost**](TokenPost.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Published post |  -  |
**400** | MISSING_PARAMETER or INVALID_PARAMETER. The parameter field names the missing or invalid value. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | ACCESS_DENIED for view-only access. Publishing is also refused for a blocked token or when the daily limit is reached (POST_LIMIT_REACHED). |  -  |
**404** | The token does not exist or is not yours. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_token_vote**
> TokenVote create_token_vote(name, title, description, end_date, options_0_title, options_1_title, options_0_image=options_0_image, options_1_image=options_1_image, options_2_title=options_2_title, options_2_image=options_2_image, options_3_title=options_3_title, options_3_image=options_3_image, options_4_title=options_4_title, options_4_image=options_4_image, options_5_title=options_5_title, options_5_image=options_5_image, options_6_title=options_6_title, options_6_image=options_6_image, options_7_title=options_7_title, options_7_image=options_7_image, options_8_title=options_8_title, options_8_image=options_8_image, options_9_title=options_9_title, options_9_image=options_9_image, options_10_title=options_10_title, options_10_image=options_10_image, options_11_title=options_11_title, options_11_image=options_11_image, options_12_title=options_12_title, options_12_image=options_12_image, options_13_title=options_13_title, options_13_image=options_13_image, options_14_title=options_14_title, options_14_image=options_14_image, options_15_title=options_15_title, options_15_image=options_15_image, options_16_title=options_16_title, options_16_image=options_16_image, options_17_title=options_17_title, options_17_image=options_17_image, options_18_title=options_18_title, options_18_image=options_18_image, options_19_title=options_19_title, options_19_image=options_19_image, options_20_title=options_20_title, options_20_image=options_20_image, options_21_title=options_21_title, options_21_image=options_21_image, options_22_title=options_22_title, options_22_image=options_22_image, options_23_title=options_23_title, options_23_image=options_23_image, options_24_title=options_24_title, options_24_image=options_24_image, options_25_title=options_25_title, options_25_image=options_25_image, options_26_title=options_26_title, options_26_image=options_26_image, options_27_title=options_27_title, options_27_image=options_27_image, options_28_title=options_28_title, options_28_image=options_28_image, options_29_title=options_29_title, options_29_image=options_29_image, options_30_title=options_30_title, options_30_image=options_30_image, options_31_title=options_31_title, options_31_image=options_31_image)

Ask your token holders a question

Holders vote on the website. Votes count towards the same daily limit as on the site. Use JSON without images or multipart form fields such as options[0][title] and options[0][image] for each answer. Images are optional JPEG, PNG, WebP or BMP files, at least 200 by 200 pixels and at most 4 MB each.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.token_vote import TokenVote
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
    name = 'name_example' # str | Token name, with spaces encoded or replaced by dashes
    title = 'title_example' # str | 
    description = 'description_example' # str | 
    end_date = '2013-10-20T19:20:30+01:00' # datetime | No more than three months ahead. The site gives holders at least one hour to vote.
    options_0_title = 'options_0_title_example' # str | 
    options_1_title = 'options_1_title_example' # str | 
    options_0_image = None # bytes |  (optional)
    options_1_image = None # bytes |  (optional)
    options_2_title = 'options_2_title_example' # str |  (optional)
    options_2_image = None # bytes |  (optional)
    options_3_title = 'options_3_title_example' # str |  (optional)
    options_3_image = None # bytes |  (optional)
    options_4_title = 'options_4_title_example' # str |  (optional)
    options_4_image = None # bytes |  (optional)
    options_5_title = 'options_5_title_example' # str |  (optional)
    options_5_image = None # bytes |  (optional)
    options_6_title = 'options_6_title_example' # str |  (optional)
    options_6_image = None # bytes |  (optional)
    options_7_title = 'options_7_title_example' # str |  (optional)
    options_7_image = None # bytes |  (optional)
    options_8_title = 'options_8_title_example' # str |  (optional)
    options_8_image = None # bytes |  (optional)
    options_9_title = 'options_9_title_example' # str |  (optional)
    options_9_image = None # bytes |  (optional)
    options_10_title = 'options_10_title_example' # str |  (optional)
    options_10_image = None # bytes |  (optional)
    options_11_title = 'options_11_title_example' # str |  (optional)
    options_11_image = None # bytes |  (optional)
    options_12_title = 'options_12_title_example' # str |  (optional)
    options_12_image = None # bytes |  (optional)
    options_13_title = 'options_13_title_example' # str |  (optional)
    options_13_image = None # bytes |  (optional)
    options_14_title = 'options_14_title_example' # str |  (optional)
    options_14_image = None # bytes |  (optional)
    options_15_title = 'options_15_title_example' # str |  (optional)
    options_15_image = None # bytes |  (optional)
    options_16_title = 'options_16_title_example' # str |  (optional)
    options_16_image = None # bytes |  (optional)
    options_17_title = 'options_17_title_example' # str |  (optional)
    options_17_image = None # bytes |  (optional)
    options_18_title = 'options_18_title_example' # str |  (optional)
    options_18_image = None # bytes |  (optional)
    options_19_title = 'options_19_title_example' # str |  (optional)
    options_19_image = None # bytes |  (optional)
    options_20_title = 'options_20_title_example' # str |  (optional)
    options_20_image = None # bytes |  (optional)
    options_21_title = 'options_21_title_example' # str |  (optional)
    options_21_image = None # bytes |  (optional)
    options_22_title = 'options_22_title_example' # str |  (optional)
    options_22_image = None # bytes |  (optional)
    options_23_title = 'options_23_title_example' # str |  (optional)
    options_23_image = None # bytes |  (optional)
    options_24_title = 'options_24_title_example' # str |  (optional)
    options_24_image = None # bytes |  (optional)
    options_25_title = 'options_25_title_example' # str |  (optional)
    options_25_image = None # bytes |  (optional)
    options_26_title = 'options_26_title_example' # str |  (optional)
    options_26_image = None # bytes |  (optional)
    options_27_title = 'options_27_title_example' # str |  (optional)
    options_27_image = None # bytes |  (optional)
    options_28_title = 'options_28_title_example' # str |  (optional)
    options_28_image = None # bytes |  (optional)
    options_29_title = 'options_29_title_example' # str |  (optional)
    options_29_image = None # bytes |  (optional)
    options_30_title = 'options_30_title_example' # str |  (optional)
    options_30_image = None # bytes |  (optional)
    options_31_title = 'options_31_title_example' # str |  (optional)
    options_31_image = None # bytes |  (optional)

    try:
        # Ask your token holders a question
        api_response = api_instance.create_token_vote(name, title, description, end_date, options_0_title, options_1_title, options_0_image=options_0_image, options_1_image=options_1_image, options_2_title=options_2_title, options_2_image=options_2_image, options_3_title=options_3_title, options_3_image=options_3_image, options_4_title=options_4_title, options_4_image=options_4_image, options_5_title=options_5_title, options_5_image=options_5_image, options_6_title=options_6_title, options_6_image=options_6_image, options_7_title=options_7_title, options_7_image=options_7_image, options_8_title=options_8_title, options_8_image=options_8_image, options_9_title=options_9_title, options_9_image=options_9_image, options_10_title=options_10_title, options_10_image=options_10_image, options_11_title=options_11_title, options_11_image=options_11_image, options_12_title=options_12_title, options_12_image=options_12_image, options_13_title=options_13_title, options_13_image=options_13_image, options_14_title=options_14_title, options_14_image=options_14_image, options_15_title=options_15_title, options_15_image=options_15_image, options_16_title=options_16_title, options_16_image=options_16_image, options_17_title=options_17_title, options_17_image=options_17_image, options_18_title=options_18_title, options_18_image=options_18_image, options_19_title=options_19_title, options_19_image=options_19_image, options_20_title=options_20_title, options_20_image=options_20_image, options_21_title=options_21_title, options_21_image=options_21_image, options_22_title=options_22_title, options_22_image=options_22_image, options_23_title=options_23_title, options_23_image=options_23_image, options_24_title=options_24_title, options_24_image=options_24_image, options_25_title=options_25_title, options_25_image=options_25_image, options_26_title=options_26_title, options_26_image=options_26_image, options_27_title=options_27_title, options_27_image=options_27_image, options_28_title=options_28_title, options_28_image=options_28_image, options_29_title=options_29_title, options_29_image=options_29_image, options_30_title=options_30_title, options_30_image=options_30_image, options_31_title=options_31_title, options_31_image=options_31_image)
        print("The response of MintMeApi->create_token_vote:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->create_token_vote: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Token name, with spaces encoded or replaced by dashes | 
 **title** | **str**|  | 
 **description** | **str**|  | 
 **end_date** | **datetime**| No more than three months ahead. The site gives holders at least one hour to vote. | 
 **options_0_title** | **str**|  | 
 **options_1_title** | **str**|  | 
 **options_0_image** | **bytes**|  | [optional] 
 **options_1_image** | **bytes**|  | [optional] 
 **options_2_title** | **str**|  | [optional] 
 **options_2_image** | **bytes**|  | [optional] 
 **options_3_title** | **str**|  | [optional] 
 **options_3_image** | **bytes**|  | [optional] 
 **options_4_title** | **str**|  | [optional] 
 **options_4_image** | **bytes**|  | [optional] 
 **options_5_title** | **str**|  | [optional] 
 **options_5_image** | **bytes**|  | [optional] 
 **options_6_title** | **str**|  | [optional] 
 **options_6_image** | **bytes**|  | [optional] 
 **options_7_title** | **str**|  | [optional] 
 **options_7_image** | **bytes**|  | [optional] 
 **options_8_title** | **str**|  | [optional] 
 **options_8_image** | **bytes**|  | [optional] 
 **options_9_title** | **str**|  | [optional] 
 **options_9_image** | **bytes**|  | [optional] 
 **options_10_title** | **str**|  | [optional] 
 **options_10_image** | **bytes**|  | [optional] 
 **options_11_title** | **str**|  | [optional] 
 **options_11_image** | **bytes**|  | [optional] 
 **options_12_title** | **str**|  | [optional] 
 **options_12_image** | **bytes**|  | [optional] 
 **options_13_title** | **str**|  | [optional] 
 **options_13_image** | **bytes**|  | [optional] 
 **options_14_title** | **str**|  | [optional] 
 **options_14_image** | **bytes**|  | [optional] 
 **options_15_title** | **str**|  | [optional] 
 **options_15_image** | **bytes**|  | [optional] 
 **options_16_title** | **str**|  | [optional] 
 **options_16_image** | **bytes**|  | [optional] 
 **options_17_title** | **str**|  | [optional] 
 **options_17_image** | **bytes**|  | [optional] 
 **options_18_title** | **str**|  | [optional] 
 **options_18_image** | **bytes**|  | [optional] 
 **options_19_title** | **str**|  | [optional] 
 **options_19_image** | **bytes**|  | [optional] 
 **options_20_title** | **str**|  | [optional] 
 **options_20_image** | **bytes**|  | [optional] 
 **options_21_title** | **str**|  | [optional] 
 **options_21_image** | **bytes**|  | [optional] 
 **options_22_title** | **str**|  | [optional] 
 **options_22_image** | **bytes**|  | [optional] 
 **options_23_title** | **str**|  | [optional] 
 **options_23_image** | **bytes**|  | [optional] 
 **options_24_title** | **str**|  | [optional] 
 **options_24_image** | **bytes**|  | [optional] 
 **options_25_title** | **str**|  | [optional] 
 **options_25_image** | **bytes**|  | [optional] 
 **options_26_title** | **str**|  | [optional] 
 **options_26_image** | **bytes**|  | [optional] 
 **options_27_title** | **str**|  | [optional] 
 **options_27_image** | **bytes**|  | [optional] 
 **options_28_title** | **str**|  | [optional] 
 **options_28_image** | **bytes**|  | [optional] 
 **options_29_title** | **str**|  | [optional] 
 **options_29_image** | **bytes**|  | [optional] 
 **options_30_title** | **str**|  | [optional] 
 **options_30_image** | **bytes**|  | [optional] 
 **options_31_title** | **str**|  | [optional] 
 **options_31_image** | **bytes**|  | [optional] 

### Return type

[**TokenVote**](TokenVote.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: multipart/form-data, application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Vote with the address to share with holders |  -  |
**400** | A required field is missing (MISSING_PARAMETER) or a value is invalid (INVALID_PARAMETER). The parameter field names it. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Visitor tokens from Sign in with MintMe cannot create or delete votes. View-only sessions get ACCESS_DENIED. Creation also fails if you cannot post (ACCESS_DENIED) or have reached the daily limit (VOTE_LIMIT_REACHED). |  -  |
**404** | The vote does not exist or you do not own the token |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_webhook**
> CreateWebhook201Response create_webhook(create_webhook_request)

Create a webhook for a token you own

MintMe sends a POST request with a JSON body to your address when a chosen event happens.<br>Body: id, type, timestamp and data. data.token has the name and the page address of the token, the rest depends on the type:<br>post.created: post (id, title, url, holdersOnly, content)<br>post.commented: post (id, title, url, holdersOnly), comment (id, url, author, content)<br>donation: donation (id, amount, currency, donor)<br>airdrop.created: airdrop (id, url, amount, participants, reward, endsAt)<br>airdrop.ended: the same and claimedAmount<br>token.deployed: deploy (network, address, txHash)<br>When holdersOnly is true, content is null.<br>Requests are signed as described on standardwebhooks.com: check the headers webhook-id, webhook-timestamp and webhook-signature with the secret returned here. Its libraries for many languages do it for you.<br>Answer with any 2xx status within 5 seconds. Otherwise we try again after 5 seconds, 5 minutes, 30 minutes, 2 hours and 5 hours. One event can arrive more than once, always with the same webhook-id. After 100 failed attempts in a row the webhook is switched off.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.create_webhook201_response import CreateWebhook201Response
from mintme_api.models.create_webhook_request import CreateWebhookRequest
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
    create_webhook_request = mintme_api.CreateWebhookRequest() # CreateWebhookRequest | JSON Payload

    try:
        # Create a webhook for a token you own
        api_response = api_instance.create_webhook(create_webhook_request)
        print("The response of MintMeApi->create_webhook:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->create_webhook: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_webhook_request** | [**CreateWebhookRequest**](CreateWebhookRequest.md)| JSON Payload | 

### Return type

[**CreateWebhook201Response**](CreateWebhook201Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Returns the webhook with its secret. The secret is shown only once. |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | You do not own a token with this name |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_bounty**
> delete_bounty(id)

Delete a bounty and recover the unused tokens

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
    id = 56 # int | Bounty ID

    try:
        # Delete a bounty and recover the unused tokens
        api_instance.delete_bounty(id)
    except Exception as e:
        print("Exception when calling MintMeApi->delete_bounty: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Bounty ID | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Bounty deleted |  -  |
**400** | REWARD_UNAVAILABLE: the reserve could not be verified. Contact support before trying again. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | You used a visitor token from Sign in with MintMe or the account is in view-only mode (ACCESS_DENIED). |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the bounty is missing (BOUNTY_NOT_FOUND) or finished and cannot be edited (REWARD_UNAVAILABLE), or the application was not found for this bounty (APPLICANT_NOT_FOUND). |  -  |
**409** | Pay or remove accepted participants first (BOUNTY_PENDING) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_post_comment**
> delete_post_comment(id)

Delete your comment or any comment under your post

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
    id = 56 # int | Comment ID

    try:
        # Delete your comment or any comment under your post
        api_instance.delete_post_comment(id)
    except Exception as e:
        print("Exception when calling MintMeApi->delete_post_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Comment ID | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Comment deleted |  -  |
**400** | Invalid id (INVALID_PARAMETER) |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | You cannot delete this comment (ACCESS_DENIED) |  -  |
**404** | Comment not found (COMMENT_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_product**
> delete_product(id)

Remove a product from your shop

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
    id = 56 # int | Product ID

    try:
        # Remove a product from your shop
        api_instance.delete_product(id)
    except Exception as e:
        print("Exception when calling MintMeApi->delete_product: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Product ID | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Product deleted |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | View only (ACCESS_DENIED) |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the product is missing (PRODUCT_NOT_FOUND) or finished (REWARD_UNAVAILABLE), or the order does not belong to this product (ORDER_NOT_FOUND). |  -  |
**409** | Deliver or refund waiting orders first (PENDING_ORDERS) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_signup_bonus**
> delete_signup_bonus(name)

Stop giving out the sign-up bonus and get the unused tokens back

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
    name = 'Moon-Cats' # str | Your token name, with spaces or dashes

    try:
        # Stop giving out the sign-up bonus and get the unused tokens back
        api_instance.delete_signup_bonus(name)
    except Exception as e:
        print("Exception when calling MintMeApi->delete_signup_bonus: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Your token name, with spaces or dashes | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Link removed and unused tokens returned |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | A visitor token from \&quot;Sign in with MintMe\&quot; cannot change a sign-up link. View-only sessions get \&quot;View only\&quot; and blocked tokens get \&quot;Access Forbidden\&quot; (both ACCESS_DENIED). |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND) or there is no sign-up link to read or remove (SIGNUP_BONUS_NOT_FOUND) |  -  |
**409** | All places are taken. The link stays because there are no tokens left to return (SIGNUP_BONUS_FULL) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_token_initial_orders**
> delete_token_initial_orders(name, market=market)

Cancel the remaining initial sell offers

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
    name = 'Moon-Cats' # str | 
    market = 'MINTME' # str | Price currency (optional) (default to 'MINTME')

    try:
        # Cancel the remaining initial sell offers
        api_instance.delete_token_initial_orders(name, market=market)
    except Exception as e:
        print("Exception when calling MintMeApi->delete_token_initial_orders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**|  | 
 **market** | **str**| Price currency | [optional] [default to &#39;MINTME&#39;]

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Remaining offers cancelled |  -  |
**400** | INVALID_PARAMETER, TOKEN_NOT_DEPLOYED, LIQUIDITY_TOKEN, MARKET_NOT_FOUND, ORDER_FAILED or TOO_MANY_REQUESTS. For ORDER_FAILED check your open orders before retrying. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | ACCESS_DENIED, TRADING_DISABLED or TOO_MANY_REQUESTS. Wait between order requests, including cancellations. |  -  |
**404** | TOKEN_NOT_FOUND: no such token in your account |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_token_post**
> delete_token_post(id)

Delete one of your posts and its comments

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
    id = 56 # int | Post number

    try:
        # Delete one of your posts and its comments
        api_instance.delete_token_post(id)
    except Exception as e:
        print("Exception when calling MintMeApi->delete_token_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Post number | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Post deleted |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | ACCESS_DENIED for view-only access. Publishing is also refused for a blocked token or when the daily limit is reached (POST_LIMIT_REACHED). |  -  |
**404** | The post does not exist, was deleted or is not yours. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_token_vote**
> delete_token_vote(id)

Delete a vote on your token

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
    id = 56 # int | Vote ID

    try:
        # Delete a vote on your token
        api_instance.delete_token_vote(id)
    except Exception as e:
        print("Exception when calling MintMeApi->delete_token_vote: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Vote ID | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Vote deleted |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Visitor tokens from Sign in with MintMe cannot create or delete votes. View-only sessions get ACCESS_DENIED. Creation also fails if you cannot post (ACCESS_DENIED) or have reached the daily limit (VOTE_LIMIT_REACHED). |  -  |
**404** | The vote does not exist or you do not own the token |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_webhook**
> delete_webhook(id)

Delete a webhook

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
    id = 56 # int | Webhook identifier

    try:
        # Delete a webhook
        api_instance.delete_webhook(id)
    except Exception as e:
        print("Exception when calling MintMeApi->delete_webhook: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Webhook identifier | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Webhook deleted |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | Webhook not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deliver_product_order**
> ShopOrder deliver_product_order(id, order_id)

Mark an order as delivered and notify the buyer

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.shop_order import ShopOrder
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
    id = 56 # int | Product ID
    order_id = 56 # int | Order ID for this product

    try:
        # Mark an order as delivered and notify the buyer
        api_response = api_instance.deliver_product_order(id, order_id)
        print("The response of MintMeApi->deliver_product_order:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->deliver_product_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Product ID | 
 **order_id** | **int**| Order ID for this product | 

### Return type

[**ShopOrder**](ShopOrder.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Delivered order |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | View only (ACCESS_DENIED) |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the product is missing (PRODUCT_NOT_FOUND) or finished (REWARD_UNAVAILABLE), or the order does not belong to this product (ORDER_NOT_FOUND). |  -  |
**409** | Already delivered (REWARD_UNAVAILABLE) or a refund has started (REFUND_ALREADY_STARTED) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deploy_token**
> DeployToken202Response deploy_token(name, deploy_token_request)

Launch your token from your balance or by mining

Choose a blockchain and market from GET deployment. Liquidity Tokens use the blockchain's own market. They and Solana tokens must release 100% immediately. Use the site for wallet payments, additional blockchains or purchases at launch.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.deploy_token202_response import DeployToken202Response
from mintme_api.models.deploy_token_request import DeployTokenRequest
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
    name = 'Moon-Cats' # str | 
    deploy_token_request = mintme_api.DeployTokenRequest() # DeployTokenRequest | 

    try:
        # Launch your token from your balance or by mining
        api_response = api_instance.deploy_token(name, deploy_token_request)
        print("The response of MintMeApi->deploy_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->deploy_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**|  | 
 **deploy_token_request** | [**DeployTokenRequest**](DeployTokenRequest.md)|  | 

### Return type

[**DeployToken202Response**](DeployToken202Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Launch started |  -  |
**400** | MISSING_PARAMETER, INVALID_PARAMETER, CURRENCY_NOT_FOUND, NETWORK_UNAVAILABLE, MARKET_NOT_FOUND, INSUFFICIENT_BALANCE, MINING_UNAVAILABLE, TOKEN_DEPLOYMENT_PENDING, TOKEN_ALREADY_DEPLOYED, BOUNTY_PENDING, TOKENS_FROZEN, LAUNCH_PURCHASE_REQUIRED, INTERNAL_ERROR or TOO_MANY_REQUESTS |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The token is blocked, the account is in view-only mode, or you used a visitor token from Sign in with MintMe. |  -  |
**404** | TOKEN_NOT_FOUND: no such token in your account |  -  |
**409** | INSUFFICIENT_HASHES: keep mining. Nothing was spent. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **edit_bounty**
> Bounty edit_bounty(id, bounty_fields)

Change only the bounty fields you send

Changing the number of places adjusts the reserve. The price cannot change.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.bounty import Bounty
from mintme_api.models.bounty_fields import BountyFields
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
    id = 56 # int | Bounty ID
    bounty_fields = mintme_api.BountyFields() # BountyFields | 

    try:
        # Change only the bounty fields you send
        api_response = api_instance.edit_bounty(id, bounty_fields)
        print("The response of MintMeApi->edit_bounty:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->edit_bounty: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Bounty ID | 
 **bounty_fields** | [**BountyFields**](BountyFields.md)|  | 

### Return type

[**Bounty**](Bounty.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Bounty and its website address |  -  |
**400** | MISSING_PARAMETER or INVALID_PARAMETER names the field. INSUFFICIENT_BALANCE means the reserve cannot be funded. For REWARD_UNAVAILABLE contact support before trying again. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | You used a visitor token from Sign in with MintMe or the account is in view-only mode (ACCESS_DENIED). |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the bounty is missing (BOUNTY_NOT_FOUND) or finished and cannot be edited (REWARD_UNAVAILABLE), or the application was not found for this bounty (APPLICANT_NOT_FOUND). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **edit_contest**
> ContestDetails edit_contest(id, edit_contest_request)

Change the description or extend an open contest

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.contest_details import ContestDetails
from mintme_api.models.edit_contest_request import EditContestRequest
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
    id = 56 # int | 
    edit_contest_request = mintme_api.EditContestRequest() # EditContestRequest | 

    try:
        # Change the description or extend an open contest
        api_response = api_instance.edit_contest(id, edit_contest_request)
        print("The response of MintMeApi->edit_contest:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->edit_contest: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **edit_contest_request** | [**EditContestRequest**](EditContestRequest.md)|  | 

### Return type

[**ContestDetails**](ContestDetails.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated contest |  -  |
**400** | INVALID_PARAMETER or contest no longer open (CONTEST_UNAVAILABLE) |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Use both API key headers or an OAuth token from client_credentials. Visitor sign-in cannot access contests. View-only sessions cannot make changes. While your token is blocked, you can read contests but cannot create or edit them, hide or show entries, or pay winners. |  -  |
**404** | Contest missing (CONTEST_NOT_FOUND) or token not yours (TOKEN_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **edit_contest_entry**
> ContestEntry edit_contest_entry(id, entry_id, edit_contest_entry_request)

Hide or show an entry on the website

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.contest_entry import ContestEntry
from mintme_api.models.edit_contest_entry_request import EditContestEntryRequest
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
    id = 56 # int | 
    entry_id = 56 # int | 
    edit_contest_entry_request = mintme_api.EditContestEntryRequest() # EditContestEntryRequest | 

    try:
        # Hide or show an entry on the website
        api_response = api_instance.edit_contest_entry(id, entry_id, edit_contest_entry_request)
        print("The response of MintMeApi->edit_contest_entry:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->edit_contest_entry: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **entry_id** | **int**|  | 
 **edit_contest_entry_request** | [**EditContestEntryRequest**](EditContestEntryRequest.md)|  | 

### Return type

[**ContestEntry**](ContestEntry.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated entry |  -  |
**400** | Send a boolean for hidden (INVALID_PARAMETER) |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Use both API key headers or an OAuth token from client_credentials. Visitor sign-in cannot access contests. View-only sessions cannot make changes. While your token is blocked, you can read contests but cannot create or edit them, hide or show entries, or pay winners. |  -  |
**404** | CONTEST_NOT_FOUND, TOKEN_NOT_FOUND or entry outside this contest (CONTEST_ENTRY_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **edit_post_comment**
> PostComment edit_post_comment(id, comment_input)

Replace the text of your own comment

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.comment_input import CommentInput
from mintme_api.models.post_comment import PostComment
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
    id = 56 # int | Comment ID
    comment_input = mintme_api.CommentInput() # CommentInput | 

    try:
        # Replace the text of your own comment
        api_response = api_instance.edit_post_comment(id, comment_input)
        print("The response of MintMeApi->edit_post_comment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->edit_post_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Comment ID | 
 **comment_input** | [**CommentInput**](CommentInput.md)|  | 

### Return type

[**PostComment**](PostComment.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated comment |  -  |
**400** | Missing content or invalid content or id (MISSING_PARAMETER, INVALID_PARAMETER) |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | You cannot edit this comment (ACCESS_DENIED) |  -  |
**404** | Comment not found (COMMENT_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **edit_product**
> ShopProduct edit_product(id, shop_fields)

Change only the product fields you send

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.shop_fields import ShopFields
from mintme_api.models.shop_product import ShopProduct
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
    id = 56 # int | Product ID
    shop_fields = mintme_api.ShopFields() # ShopFields | 

    try:
        # Change only the product fields you send
        api_response = api_instance.edit_product(id, shop_fields)
        print("The response of MintMeApi->edit_product:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->edit_product: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Product ID | 
 **shop_fields** | [**ShopFields**](ShopFields.md)|  | 

### Return type

[**ShopProduct**](ShopProduct.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated product. Existing orders keep their price. |  -  |
**400** | MISSING_PARAMETER or INVALID_PARAMETER. Check parameter for the field name. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | View only (ACCESS_DENIED) |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the product is missing (PRODUCT_NOT_FOUND) or finished (REWARD_UNAVAILABLE), or the order does not belong to this product (ORDER_NOT_FOUND). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **edit_token_post**
> TokenPost edit_token_post(id, token_post_fields)

Change only the post fields you send

Send at least one field. The address stays the same even if you change the title. Check warning for rewards your balance cannot cover.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.token_post import TokenPost
from mintme_api.models.token_post_fields import TokenPostFields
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
    id = 56 # int | Post number
    token_post_fields = mintme_api.TokenPostFields() # TokenPostFields | 

    try:
        # Change only the post fields you send
        api_response = api_instance.edit_token_post(id, token_post_fields)
        print("The response of MintMeApi->edit_token_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->edit_token_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Post number | 
 **token_post_fields** | [**TokenPostFields**](TokenPostFields.md)|  | 

### Return type

[**TokenPost**](TokenPost.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated post |  -  |
**400** | MISSING_PARAMETER or INVALID_PARAMETER. The parameter field names the missing or invalid value. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | ACCESS_DENIED for view-only access. Publishing is also refused for a blocked token or when the daily limit is reached (POST_LIMIT_REACHED). |  -  |
**404** | The post does not exist, was deleted or is not yours. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **end_airdrop**
> end_airdrop(name)

End your running airdrop

Returns unclaimed tokens to your balance, even after the deadline if the automatic refund is still pending. Either kind of API key works.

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
    name = 'Moon-Cats' # str | Your token name. Use dashes or %20 for spaces.

    try:
        # End your running airdrop
        api_instance.end_airdrop(name)
    except Exception as e:
        print("Exception when calling MintMeApi->end_airdrop: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Your token name. Use dashes or %20 for spaces. | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Airdrop ended |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | ACCESS_DENIED: view only or blocked token |  -  |
**404** | TOKEN_NOT_FOUND: not your token. AIRDROP_NOT_FOUND: no running airdrop. |  -  |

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

# **get_airdrop**
> Airdrop get_airdrop(name)

Check your running airdrop

Subtract claimedParticipants from participants and round down to find how many more people can claim without further referrals. Either kind of API key works.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.airdrop import Airdrop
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
    name = 'Moon-Cats' # str | Your token name. Use dashes or %20 for spaces.

    try:
        # Check your running airdrop
        api_response = api_instance.get_airdrop(name)
        print("The response of MintMeApi->get_airdrop:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_airdrop: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Your token name. Use dashes or %20 for spaces. | 

### Return type

[**Airdrop**](Airdrop.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Running airdrop |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | TOKEN_NOT_FOUND: not your token. AIRDROP_NOT_FOUND: no running airdrop. |  -  |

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
**200** | Returns detailed summary for each crypto or deployed token available on the exchange. Coins listed on CoinMarketCap have unified_cryptoasset_id (their CoinMarketCap id); tokens have contractAddress (same as token_address). can_deposit and can_withdraw show whether deposits and withdrawals are open at the moment; an asset on several networks is open when at least one of them works. |  -  |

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

# **get_bounty**
> Bounty get_bounty(id)

Get one of your bounties

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.bounty import Bounty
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
    id = 56 # int | Bounty ID

    try:
        # Get one of your bounties
        api_response = api_instance.get_bounty(id)
        print("The response of MintMeApi->get_bounty:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_bounty: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Bounty ID | 

### Return type

[**Bounty**](Bounty.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Bounty and its website address |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Visitor tokens from Sign in with MintMe cannot access this operation. Use your API keys instead. |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the bounty is missing (BOUNTY_NOT_FOUND) or finished and cannot be edited (REWARD_UNAVAILABLE), or the application was not found for this bounty (APPLICANT_NOT_FOUND). |  -  |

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

# **get_contest**
> ContestDetails get_contest(id)

Read your contest, including hidden entries and the fee per prize

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.contest_details import ContestDetails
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
    id = 56 # int | 

    try:
        # Read your contest, including hidden entries and the fee per prize
        api_response = api_instance.get_contest(id)
        print("The response of MintMeApi->get_contest:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_contest: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**ContestDetails**](ContestDetails.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Contest and entries |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Use both API key headers or an OAuth token from client_credentials. Visitor sign-in cannot access contests. View-only sessions cannot make changes. While your token is blocked, you can read contests but cannot create or edit them, hide or show entries, or pay winners. |  -  |
**404** | Contest missing (CONTEST_NOT_FOUND) or token not yours (TOKEN_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_conversation_messages**
> List[PrivateMessage] get_conversation_messages(id, after=after)

Read private messages without marking them as read

Returns up to 100 messages, oldest first. Use the last ID as after for the next page.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.private_message import PrivateMessage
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
    id = 56 # int | Conversation ID
    after = 0 # int | Only messages with a higher ID (optional) (default to 0)

    try:
        # Read private messages without marking them as read
        api_response = api_instance.get_conversation_messages(id, after=after)
        print("The response of MintMeApi->get_conversation_messages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_conversation_messages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Conversation ID | 
 **after** | **int**| Only messages with a higher ID | [optional] [default to 0]

### Return type

[**List[PrivateMessage]**](PrivateMessage.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Messages |  -  |
**400** | Missing or invalid parameter (MISSING_PARAMETER or INVALID_PARAMETER). id must be positive, after must be zero or higher, and body must contain non-whitespace text of at most 1000 characters. |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | Conversation does not exist or you are not a participant |  -  |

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

# **get_discord_roles**
> GetDiscordRoles200Response get_discord_roles(name)

List Discord roles and their minimum token balances

Use both API keys. Connect or disconnect a server on the website at connectUrl. When connected is false the list is empty. A saved limit stays visible even if the bot can no longer assign the role.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.get_discord_roles200_response import GetDiscordRoles200Response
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
    name = 'name_example' # str | Your token name, with spaces encoded or replaced by dashes

    try:
        # List Discord roles and their minimum token balances
        api_response = api_instance.get_discord_roles(name)
        print("The response of MintMeApi->get_discord_roles:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_discord_roles: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Your token name, with spaces encoded or replaced by dashes | 

### Return type

[**GetDiscordRoles200Response**](GetDiscordRoles200Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Connection and role settings |  -  |
**400** | The bot cannot manage roles (DISCORD_ROLE_FORBIDDEN) |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The account may not do this, or not now, for example because the request came too soon after the previous one |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND) |  -  |
**502** | Discord did not answer (DISCORD_UNAVAILABLE) |  -  |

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

# **get_holdings**
> Holdings get_holdings(token, min=min)

Returns whether the signed-in user holds at least the given amount of a token

Answers whether the signed-in user holds at least `min` of a token, for example to admit holders of 100 tokens to a group or to unlock a character in a game. The exact balance is not returned.

Counted, the same way as for the Discord roles of a token:

- the available balance on MintMe, also of a token that is not deployed to a blockchain,
- the balance of every blockchain wallet connected to the MintMe account.

Not counted: bonus tokens, tokens in open sell orders and the locked tokens of the token's creator.

`complete` is `false` when a connected wallet could not be read at the moment. The user may then hold more than was counted, so do not take access away because of `holds: false` with `complete: false`: ask again later. `holds: true` stands in any case, because an unread wallet could only add to it.

Works with a token of "Sign in with MintMe" that has the scope `holdings` (see `/dev/api/v2/auth/user/me`). API keys and `client_credentials` tokens check the holdings of their owner.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.holdings import Holdings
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
    token = 'token_example' # str | Token name
    min = '100' # str | Amount to hold: a positive decimal number with up to 12 decimal places. Without it any amount above zero counts. (optional)

    try:
        # Returns whether the signed-in user holds at least the given amount of a token
        api_response = api_instance.get_holdings(token, min=min)
        print("The response of MintMeApi->get_holdings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_holdings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **str**| Token name | 
 **min** | **str**| Amount to hold: a positive decimal number with up to 12 decimal places. Without it any amount above zero counts. | [optional] 

### Return type

[**Holdings**](Holdings.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns whether the user holds the amount |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The visitor did not agree to the scope holdings |  -  |
**404** | Token not found (TOKEN_NOT_FOUND) |  -  |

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

# **get_market_rules**
> List[MarketRules] get_market_rules(market=market, offset=offset, limit=limit)

Returns the trading rules of markets: precision, minimum order, order types and fees.

Use it to build a valid order before sending it to /dev/api/v2/auth/user/orders. Without offset and limit, returns in one response every coin market (MINTME_BTC, MINTME_USDT, ...) first, then every token market traded in the last 30 days. With offset or limit, pages through all markets. With market, returns a list with that one market. Data may be up to 60 seconds old. On an order_book market the amount is always in the base currency. For market orders, we request cancellation of any unfilled part immediately, but it can still trade until cancellation is confirmed. Check status before placing a replacement order. On a bonding_curve market the curve sets the price: send only market orders (an order with a price is refused), with the amount in the quote currency to buy and in the base currency to sell; amount_precision and min_amount apply to both, and a buy order worth less than the smallest base amount is refused. The minimum order value is set in US dollars, so min_order_value changes with the exchange rate. A buy order that matches cheaper sell orders is counted at the prices of those sell orders. Token order_book markets also have an upper limit of price and order value in US dollars; an order above it is refused with the current limit in the message.

### Example


```python
import mintme_api
from mintme_api.models.market_rules import MarketRules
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
    market = 'market_example' # str | Return only this market, BASE_QUOTE as in the market field, for example MINTME_USDT. Offset and limit are then ignored. (optional)
    offset = 56 # int | Results offset [>=0]. Optional; with offset or limit, pages through all markets. (optional)
    limit = 56 # int | Results limit [>=1]. Optional; with offset or limit, pages through all markets. (optional)

    try:
        # Returns the trading rules of markets: precision, minimum order, order types and fees.
        api_response = api_instance.get_market_rules(market=market, offset=offset, limit=limit)
        print("The response of MintMeApi->get_market_rules:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_market_rules: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **market** | **str**| Return only this market, BASE_QUOTE as in the market field, for example MINTME_USDT. Offset and limit are then ignored. | [optional] 
 **offset** | **int**| Results offset [&gt;&#x3D;0]. Optional; with offset or limit, pages through all markets. | [optional] 
 **limit** | **int**| Results limit [&gt;&#x3D;1]. Optional; with offset or limit, pages through all markets. | [optional] 

### Return type

[**List[MarketRules]**](MarketRules.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of markets with their trading rules |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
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

# **get_notification_settings**
> Dict[str, GetNotificationSettings200ResponseValue] get_notification_settings()

Get website and email preferences by notification kind

Website and email: deposit, withdrawal, new_investor, new_post, new_post.rewards, deployed, token_marketing_tips, new_tip, new_message, thread.comment. Website only: new_follower, mention.post, mention.comment. True means enabled.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.get_notification_settings200_response_value import GetNotificationSettings200ResponseValue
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
        # Get website and email preferences by notification kind
        api_response = api_instance.get_notification_settings()
        print("The response of MintMeApi->get_notification_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_notification_settings: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**Dict[str, GetNotificationSettings200ResponseValue]**](GetNotificationSettings200ResponseValue.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Current settings for all configurable kinds |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | A visitor&#39;s Sign in with MintMe token cannot access notifications. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_notifications**
> List[GetNotifications200ResponseInner] get_notifications(after=after, types=types)

List account notifications, newest first

Returns up to 90 matching personal notifications plus site announcements from the last 90 days. Reading does not mark them as read. Both kinds of API key work. Save the first id for your next request with the same filters.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.get_notifications200_response_inner import GetNotifications200ResponseInner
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
    after = 'after_example' # str | Send the saved id unchanged as text to get only newer notifications. (optional)
    types = ['types_example'] # List[str] | Comma-separated kinds. Omit for all. A shop purchase is reward.participant. (optional)

    try:
        # List account notifications, newest first
        api_response = api_instance.get_notifications(after=after, types=types)
        print("The response of MintMeApi->get_notifications:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_notifications: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **after** | **str**| Send the saved id unchanged as text to get only newer notifications. | [optional] 
 **types** | [**List[str]**](str.md)| Comma-separated kinds. Omit for all. A shop purchase is reward.participant. | [optional] 

### Return type

[**List[GetNotifications200ResponseInner]**](GetNotifications200ResponseInner.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Matching notifications |  -  |
**400** | INVALID_PARAMETER: invalid after or unknown entry in types |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | A visitor&#39;s Sign in with MintMe token cannot access notifications. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_order**
> UserOrder get_order(id, base, quote)

Returns one order related to user, open or finished, with its status and filled amount

Use the id from the response of placing an order and the same base and quote. The amount is the original amount of the order. For a limit buy of a token it is the amount after the fee was set aside. A market buy is placed for a sum of money, so its amount is the amount bought, and its status is cancelled when a part of the money was not spent. The fee is what was taken so far, in feeCurrency. The timestamp is the last trade of the order, or its creation when there was none yet. A cancelled order is shown only when part of it was filled before.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.user_order import UserOrder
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
    base = 'MY_TOKEN' # str | Base name
    quote = 'MINTME' # str | Quote name

    try:
        # Returns one order related to user, open or finished, with its status and filled amount
        api_response = api_instance.get_order(id, base, quote)
        print("The response of MintMeApi->get_order:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Order identifier | 
 **base** | **str**| Base name | 
 **quote** | **str**| Quote name | 

### Return type

[**UserOrder**](UserOrder.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns the order |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | Market or order not found. Orders cancelled before any part was filled are not kept. Bonding curve tokens have no orders. An order filled a moment ago can take a second to appear. |  -  |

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

# **get_own_token**
> OwnedToken get_own_token(name)

Read one of your token pages

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.owned_token import OwnedToken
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
    name = 'Moon-Cats' # str | Use dashes or %20 for spaces

    try:
        # Read one of your token pages
        api_response = api_instance.get_own_token(name)
        print("The response of MintMeApi->get_own_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_own_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Use dashes or %20 for spaces | 

### Return type

[**OwnedToken**](OwnedToken.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Token page |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Visitor tokens from Sign in with MintMe cannot access this operation. Use your API keys instead. |  -  |
**404** | You do not own a token with this name |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_product**
> ShopProduct get_product(id)

Get a product in your shop

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.shop_product import ShopProduct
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
    id = 56 # int | Product ID

    try:
        # Get a product in your shop
        api_response = api_instance.get_product(id)
        print("The response of MintMeApi->get_product:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_product: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Product ID | 

### Return type

[**ShopProduct**](ShopProduct.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Product and its address |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the product is missing (PRODUCT_NOT_FOUND) or finished (REWARD_UNAVAILABLE), or the order does not belong to this product (ORDER_NOT_FOUND). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_promotion_history**
> List[GetPromotionHistory200ResponseInner] get_promotion_history(offset=offset, limit=limit)

List your account's promotion history, newest first

Use either kind of API key, not a visitor sign-in token. Includes purchases on the website and other promotion activity.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.get_promotion_history200_response_inner import GetPromotionHistory200ResponseInner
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
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # List your account's promotion history, newest first
        api_response = api_instance.get_promotion_history(offset=offset, limit=limit)
        print("The response of MintMeApi->get_promotion_history:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_promotion_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**List[GetPromotionHistory200ResponseInner]**](GetPromotionHistory200ResponseInner.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Your promotion history |  -  |
**400** | Invalid offset or limit (INVALID_PARAMETER) |  -  |
**401** | Missing or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_public_token**
> PublicToken get_public_token(name)

Read a public token page

Includes contracts and markets, even if the token has no recent trades. Page and market data may be cached for one minute.

### Example


```python
import mintme_api
from mintme_api.models.public_token import PublicToken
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
    name = 'Moon-Cats' # str | Use dashes or %20 for spaces

    try:
        # Read a public token page
        api_response = api_instance.get_public_token(name)
        print("The response of MintMeApi->get_public_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_public_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Use dashes or %20 for spaces | 

### Return type

[**PublicToken**](PublicToken.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Public token page |  -  |
**404** | No public token with this name (TOKEN_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_reward_link**
> RewardLink get_reward_link(id)

Check one of your rewards

Example: GET /dev/api/v2/auth/user/reward-links/17. Returns the same fields as creation. Share only active links. A claimed link cannot be used again. While the token is blocked, an active link shows as unavailable and cannot be claimed, a reservation that is not confirmed can stay pending until the block ends, and a claimed link stays claimed. claimedAt is null until payment finishes, then gives the Unix time in seconds. No recipient data is returned. If status is cancelled and cancelledAt is null, the link is disabled but the return is not confirmed. Repeat DELETE for that link to finish the return. Once confirmed, cancelledAt gives the Unix time in seconds.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.reward_link import RewardLink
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
    id = 17 # int | 

    try:
        # Check one of your rewards
        api_response = api_instance.get_reward_link(id)
        print("The response of MintMeApi->get_reward_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_reward_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**RewardLink**](RewardLink.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Reward details |  -  |
**400** | Reservation rejected or refunded |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | Reward not found (REWARD_LINK_NOT_FOUND) |  -  |
**503** | Still pending. Repeat this GET later to finish reserving the tokens. While the token is blocked, no new tokens are taken, so it can stay pending until the block ends. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_signed_in_user**
> SignedInUser get_signed_in_user()

Returns the account of the signed-in user (Sign in with MintMe)

Lets visitors of your website or game sign in with their MintMe account. It is the standard OAuth 2.0 authorization code flow:

1. In the MintMe settings create an OAuth client and enter the redirect address of your website. It must begin with `https://` (only an address on your own computer may begin with `http://`) and have no `#`.
2. Send the visitor to `https://www.mintme.com/oauth/v2/auth?response_type=code&client_id={id}&redirect_uri={address}&scope=profile&state={random}`. The visitor signs in to MintMe and allows or cancels the request. Separate several scopes with a space: `scope=profile%20holdings`.
3. The visitor returns to your redirect address with `code` and `state`, or with `error=access_denied`. Check that `state` is the one you sent.
4. Within 30 seconds send from your server `POST https://www.mintme.com/oauth/v2/token` with `grant_type=authorization_code`, `client_id`, `client_secret`, `code` and the same `redirect_uri`. You get `access_token` (valid for one hour) and `refresh_token` (valid for 14 days, use it with `grant_type=refresh_token`).
5. Call this endpoint with the header `Authorization: Bearer {access_token}`. Recognise the person by `id`: the nickname can change.

A token of this flow belongs to the visitor and opens only the endpoints of the scopes the visitor agreed to: `profile` opens this endpoint and `holdings` opens `/dev/api/v2/auth/user/holdings/{token}`. Repeated `holdings` checks with different minimum amounts can reveal the exact combined balance on MintMe and in connected wallets. Other endpoints return 403, so the token cannot trade or withdraw funds. API keys and `client_credentials` tokens also work here and return their owner.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.signed_in_user import SignedInUser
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
        # Returns the account of the signed-in user (Sign in with MintMe)
        api_response = api_instance.get_signed_in_user()
        print("The response of MintMeApi->get_signed_in_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_signed_in_user: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**SignedInUser**](SignedInUser.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns the account of the signed-in user |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The visitor did not agree to the scope profile |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_signup_bonus**
> SignupBonus get_signup_bonus(name)

See the sign-up link and how many places are left

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.signup_bonus import SignupBonus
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
    name = 'Moon-Cats' # str | Your token name, with spaces or dashes

    try:
        # See the sign-up link and how many places are left
        api_response = api_instance.get_signup_bonus(name)
        print("The response of MintMeApi->get_signup_bonus:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_signup_bonus: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Your token name, with spaces or dashes | 

### Return type

[**SignupBonus**](SignupBonus.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Current sign-up bonus |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | A visitor token from Sign in with MintMe cannot read a sign-up link |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND) or there is no sign-up link to read or remove (SIGNUP_BONUS_NOT_FOUND) |  -  |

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
**200** | Object keyed by market name; each market has base_id and quote_id (CoinMarketCap ids, when known), last_price, base_volume, quote_volume and isFrozen. An empty object when there is no market on the page. |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_token_deployment**
> GetTokenDeployment200Response get_token_deployment(name)

Check a launch or see the launch choices

Before launch, prices include the fee and any current discount. When free is true the ordinary launch costs nothing. Liquidity Tokens use liquidityMarket and pay the listed price unless paid by mining. After launch starts, the lists are empty. Poll here or subscribe to token.deployed.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.get_token_deployment200_response import GetTokenDeployment200Response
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
    name = 'Moon-Cats' # str | Your token name, with spaces encoded or replaced by dashes

    try:
        # Check a launch or see the launch choices
        api_response = api_instance.get_token_deployment(name)
        print("The response of MintMeApi->get_token_deployment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_token_deployment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Your token name, with spaces encoded or replaced by dashes | 

### Return type

[**GetTokenDeployment200Response**](GetTokenDeployment200Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Current state and available choices |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | TOKEN_NOT_FOUND: no such token in your account |  -  |
**503** | INTERNAL_ERROR: Launch prices are temporarily unavailable. Try again in 60 seconds. |  * Retry-After -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_token_deployment_mining**
> GetTokenDeploymentMining200Response get_token_deployment_mining(name)

Mine a free launch on the MintMe blockchain

For a first launch only. Ask the owner before using their processor. Load scriptUrl in a browser and start Client.User with siteKey and user. Poll every 30 seconds; confirmations can take several minutes. The website and API share the same unused hashes. When confirmed reaches needed, POST deployment with payment set to mining.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.get_token_deployment_mining200_response import GetTokenDeploymentMining200Response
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
    name = 'Moon-Cats' # str | 

    try:
        # Mine a free launch on the MintMe blockchain
        api_response = api_instance.get_token_deployment_mining(name)
        print("The response of MintMeApi->get_token_deployment_mining:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_token_deployment_mining: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**|  | 

### Return type

[**GetTokenDeploymentMining200Response**](GetTokenDeploymentMining200Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Mining settings and progress |  -  |
**400** | MINING_UNAVAILABLE for this token or NETWORK_UNAVAILABLE for MintMe |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The token is blocked, the account is in view-only mode, or you used a visitor token from Sign in with MintMe. |  -  |
**404** | TOKEN_NOT_FOUND: no such token in your account |  -  |
**502** | INTERNAL_ERROR: Cannot check confirmed hashes. Try again in a minute. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_token_holders**
> GetTokenHolders200Response get_token_holders(name, offset=offset, limit=limit, min=min)

List the holders of your token

Use either kind of private API key. Lists positive available balances, including bonuses and excluding locked tokens and tokens in sell orders, from largest to smallest. Includes your own balance when positive. Balances may be up to 30 seconds old. Increase offset by the number returned to read the next page.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.get_token_holders200_response import GetTokenHolders200Response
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
    name = 'Moon-Cats' # str | Your token name. Use dashes or encoded spaces.
    offset = 0 # int | Number of matching holders to skip (optional) (default to 0)
    limit = 100 # int | Maximum number of holders to return (optional) (default to 100)
    min = '100' # str | Include holders with at least this amount. Use a nonnegative number with up to 12 decimal places. (optional)

    try:
        # List the holders of your token
        api_response = api_instance.get_token_holders(name, offset=offset, limit=limit, min=min)
        print("The response of MintMeApi->get_token_holders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_token_holders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Your token name. Use dashes or encoded spaces. | 
 **offset** | **int**| Number of matching holders to skip | [optional] [default to 0]
 **limit** | **int**| Maximum number of holders to return | [optional] [default to 100]
 **min** | **str**| Include holders with at least this amount. Use a nonnegative number with up to 12 decimal places. | [optional] 

### Return type

[**GetTokenHolders200Response**](GetTokenHolders200Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Matching holders. Anonymous holders have no nickname or profile address. |  -  |
**400** | Invalid offset, limit or min |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The account is in view-only mode (ACCESS_DENIED), or you used a visitor token from Sign in with MintMe. Visitor tokens cannot read the holder list. |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND, parameter: name) |  -  |
**503** | Balances are unavailable. Try again later (INTERNAL_ERROR). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_token_post**
> TokenPost get_token_post(id)

Read one of your posts

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.token_post import TokenPost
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
    id = 56 # int | Post number

    try:
        # Read one of your posts
        api_response = api_instance.get_token_post(id)
        print("The response of MintMeApi->get_token_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_token_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Post number | 

### Return type

[**TokenPost**](TokenPost.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Post including holders-only text |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | The post does not exist, was deleted or is not yours. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_token_promotion**
> GetTokenPromotion200Response get_token_promotion(name)

Check your token's promotion and prices

Use either kind of API key, not a visitor sign-in token. Each tariff lists the price by coin. Use its duration and one of those coins to buy a promotion.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.get_token_promotion200_response import GetTokenPromotion200Response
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
    name = 'name_example' # str | Token name with spaces encoded as %20 or dashes

    try:
        # Check your token's promotion and prices
        api_response = api_instance.get_token_promotion(name)
        print("The response of MintMeApi->get_token_promotion:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_token_promotion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Token name with spaces encoded as %20 or dashes | 

### Return type

[**GetTokenPromotion200Response**](GetTokenPromotion200Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Current promotion and available tariffs |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | You cannot edit this token (ACCESS_DENIED) |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND) |  -  |
**503** | Prices unavailable (NOT_PROCESSED) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_token_sales**
> GetTokenSales200Response get_token_sales(name, start=start, end=end, offset=offset, limit=limit, format=format)

Read your sales and purchases of a token you own

Includes your completed trades on all markets of this token, including automatic prices and wallet trades. Amounts are decimal strings. For sales, value is the amount before fees. For purchases, value is the total spent, including the fee. Do not add the fee again. Net is value minus fee. Totals cover the whole period, even on an empty page. Keep the same dates and increase offset by limit until a page has fewer than limit trades.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.get_token_sales200_response import GetTokenSales200Response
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
    name = 'Moon-Cats' # str | Token name with spaces or dashes
    start = 56 # int | First Unix second to include (default 12 months ago) (optional)
    end = 56 # int | Last Unix second to include (default now) (optional)
    offset = 0 # int | Number of trades to skip (optional) (default to 0)
    limit = 100 # int | Maximum trades per page (optional) (default to 100)
    format = 'json' # str |  (optional) (default to 'json')

    try:
        # Read your sales and purchases of a token you own
        api_response = api_instance.get_token_sales(name, start=start, end=end, offset=offset, limit=limit, format=format)
        print("The response of MintMeApi->get_token_sales:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_token_sales: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Token name with spaces or dashes | 
 **start** | **int**| First Unix second to include (default 12 months ago) | [optional] 
 **end** | **int**| Last Unix second to include (default now) | [optional] 
 **offset** | **int**| Number of trades to skip | [optional] [default to 0]
 **limit** | **int**| Maximum trades per page | [optional] [default to 100]
 **format** | **str**|  | [optional] [default to &#39;json&#39;]

### Return type

[**GetTokenSales200Response**](GetTokenSales200Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, text/csv, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of trades and totals for each coin. CSV rows marked trade are followed by rows marked total, one for each side and coin. In both formats, estimated is true for older wallet sales with estimated amounts and for totals that include them. |  -  |
**400** | Invalid dates, offset, limit or format |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | View only |  -  |
**404** | No token of yours with this name |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_token_vote**
> TokenVote get_token_vote(id)

Read a vote and the result for each answer

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.token_vote import TokenVote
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
    id = 56 # int | Vote ID

    try:
        # Read a vote and the result for each answer
        api_response = api_instance.get_token_vote(id)
        print("The response of MintMeApi->get_token_vote:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_token_vote: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Vote ID | 

### Return type

[**TokenVote**](TokenVote.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Vote and results |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Visitor tokens from Sign in with MintMe cannot access this operation. Use your API keys instead. |  -  |
**404** | The vote does not exist or you do not own the token |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_token_website_file**
> GetTokenWebsiteFile200Response get_token_website_file(name)

Get the file to confirm your website

Serve the content unchanged under the returned filename at your website, then POST its base URL to this address.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.get_token_website_file200_response import GetTokenWebsiteFile200Response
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
    name = 'Moon-Cats' # str | Use dashes or %20 for spaces

    try:
        # Get the file to confirm your website
        api_response = api_instance.get_token_website_file(name)
        print("The response of MintMeApi->get_token_website_file:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_token_website_file: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Use dashes or %20 for spaces | 

### Return type

[**GetTokenWebsiteFile200Response**](GetTokenWebsiteFile200Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Confirmation file |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The token is blocked, the account is in view-only mode, or you used a visitor token from Sign in with MintMe. |  -  |
**404** | You do not own a token with this name |  -  |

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
> List[UserDeal] get_user_finished_orders(offset, limit, base=base, quote=quote, start=start, end=end, side=side)

Returns executed trades of the user

GET /dev/api/v2/auth/user/orders/finished?base=MY_TOKEN&quote=MINTME&side=buy&start=1793491200&end=1796083199&offset=0&limit=100. Despite its name this endpoint returns executed trades, not orders. For example, an exchange order filled in three parts gives three entries with the same orderId. Exchange trades keep the order in which the exchange recorded them, which can differ from trade time. Exchange, bonding-curve and external wallet (DEX) trades are in one list. All filters are optional, can be combined and are applied before offset and limit. To download a whole period, set end to a past time, keep the filters and raise offset by limit until a page has fewer than limit entries. Without start, only the last 12 months are searched; set start to read older trades. Without base and quote, a filtered search covers the coin markets and the current markets of the user's tokens; name a token market to read one that is closed now. With any filter, wallet (DEX) trades are listed only once completed, by the time they were started. For a very long history ask for shorter periods, for example one month at a time: a high offset is slower.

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
    base = 'MY_TOKEN' # str | Base name, together with quote: only trades of this market (optional)
    quote = 'MINTME' # str | Quote name, together with base (optional)
    start = 56 # int | Inclusive trade time in Unix seconds (default 12 months ago) (optional)
    end = 56 # int | Inclusive trade time in Unix seconds (default now) (optional)
    side = 'side_example' # str | Side of the user in the trade (sell|buy) (optional)

    try:
        # Returns executed trades of the user
        api_response = api_instance.get_user_finished_orders(offset, limit, base=base, quote=quote, start=start, end=end, side=side)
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
 **base** | **str**| Base name, together with quote: only trades of this market | [optional] 
 **quote** | **str**| Quote name, together with base | [optional] 
 **start** | **int**| Inclusive trade time in Unix seconds (default 12 months ago) | [optional] 
 **end** | **int**| Inclusive trade time in Unix seconds (default now) | [optional] 
 **side** | **str**| Side of the user in the trade (sell|buy) | [optional] 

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
**200** | Returns executed trades of the user. side: 1 - sell, 2 - buy. |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | Market or currency not found |  -  |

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

# **get_webhooks**
> List[Webhook] get_webhooks()

List webhooks of your tokens

A webhook is switched off (active is false) after 100 failed attempts in a row. To start it again, delete it and create a new one.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.webhook import Webhook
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
        # List webhooks of your tokens
        api_response = api_instance.get_webhooks()
        print("The response of MintMeApi->get_webhooks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->get_webhooks: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[Webhook]**](Webhook.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns webhooks of all tokens you own |  -  |
**401** | Missing or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **like_comment**
> LikeComment200Response like_comment(id)

Like a comment once, even if repeated

Likes share the site's daily limit and rewards.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.like_comment200_response import LikeComment200Response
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
    id = 56 # int | Comment ID

    try:
        # Like a comment once, even if repeated
        api_response = api_instance.like_comment(id)
        print("The response of MintMeApi->like_comment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->like_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Comment ID | 

### Return type

[**LikeComment200Response**](LikeComment200Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Comment liked |  -  |
**400** | Invalid id (INVALID_PARAMETER) |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | ACCESS_DENIED or LIKE_LIMIT_REACHED |  -  |
**404** | Comment not found (COMMENT_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **like_post**
> LikePost200Response like_post(id)

Like a post once, even if repeated

Likes share the site's daily limit and rewards.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.like_post200_response import LikePost200Response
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
    id = 56 # int | Post ID

    try:
        # Like a post once, even if repeated
        api_response = api_instance.like_post(id)
        print("The response of MintMeApi->like_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->like_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Post ID | 

### Return type

[**LikePost200Response**](LikePost200Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Post liked |  -  |
**400** | Invalid id (INVALID_PARAMETER) |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | ACCESS_DENIED or LIKE_LIMIT_REACHED |  -  |
**404** | Post not found (POST_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_bounties**
> List[Bounty] list_bounties(name)

List the active bounties of your token

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.bounty import Bounty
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
    name = 'name_example' # str | Token name with dashes or encoded spaces

    try:
        # List the active bounties of your token
        api_response = api_instance.list_bounties(name)
        print("The response of MintMeApi->list_bounties:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->list_bounties: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Token name with dashes or encoded spaces | 

### Return type

[**List[Bounty]**](Bounty.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Bounties that have not finished |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Visitor tokens from Sign in with MintMe cannot access this operation. Use your API keys instead. |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the bounty is missing (BOUNTY_NOT_FOUND) or finished and cannot be edited (REWARD_UNAVAILABLE), or the application was not found for this bounty (APPLICANT_NOT_FOUND). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_bounty_applicants**
> List[BountyApplicant] list_bounty_applicants(id)

List applications for your bounty

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.bounty_applicant import BountyApplicant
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
    id = 56 # int | Bounty ID

    try:
        # List applications for your bounty
        api_response = api_instance.list_bounty_applicants(id)
        print("The response of MintMeApi->list_bounty_applicants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->list_bounty_applicants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Bounty ID | 

### Return type

[**List[BountyApplicant]**](BountyApplicant.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pending applications, accepted people and paid participants |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Visitor tokens from Sign in with MintMe cannot access this operation. Use your API keys instead. |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the bounty is missing (BOUNTY_NOT_FOUND) or finished and cannot be edited (REWARD_UNAVAILABLE), or the application was not found for this bounty (APPLICANT_NOT_FOUND). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_contests**
> ListContests200Response list_contests(name, offset=offset)

List your token's video contests, latest end first

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.list_contests200_response import ListContests200Response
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
    name = 'name_example' # str | Use dashes or URL-encode spaces
    offset = 0 # int | Number of contests to skip (optional) (default to 0)

    try:
        # List your token's video contests, latest end first
        api_response = api_instance.list_contests(name, offset=offset)
        print("The response of MintMeApi->list_contests:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->list_contests: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Use dashes or URL-encode spaces | 
 **offset** | **int**| Number of contests to skip | [optional] [default to 0]

### Return type

[**ListContests200Response**](ListContests200Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Up to ten contests and the fee per paid prize in MINTME |  -  |
**400** | Invalid offset (INVALID_PARAMETER) |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Use both API key headers or an OAuth token from client_credentials. Visitor sign-in cannot access contests. View-only sessions cannot make changes. While your token is blocked, you can read contests but cannot create or edit them, hide or show entries, or pay winners. |  -  |
**404** | Token missing or not yours (TOKEN_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_conversations**
> List[ListConversations200ResponseInner] list_conversations()

List your private conversations

Start conversations on the website. Listing them does not mark messages as read.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.list_conversations200_response_inner import ListConversations200ResponseInner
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
        # List your private conversations
        api_response = api_instance.list_conversations()
        print("The response of MintMeApi->list_conversations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->list_conversations: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[ListConversations200ResponseInner]**](ListConversations200ResponseInner.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Your conversations |  -  |
**401** | Missing or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_own_tokens**
> List[OwnedToken] list_own_tokens()

List your tokens, including those not yet on a blockchain

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.owned_token import OwnedToken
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
        # List your tokens, including those not yet on a blockchain
        api_response = api_instance.list_own_tokens()
        print("The response of MintMeApi->list_own_tokens:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->list_own_tokens: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[OwnedToken]**](OwnedToken.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Your token pages |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Visitor tokens from Sign in with MintMe cannot access this operation. Use your API keys instead. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_post_comments**
> List[PostComment] list_post_comments(id, after=after)

Read comments on a visible post

Newest first. To poll for new comments, pass the largest comment ID you have read as after. Both kinds of API key work for comments and likes. Sign-in tokens do not.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.post_comment import PostComment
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
    id = 56 # int | Post ID
    after = 0 # int | Only IDs greater than this comment ID (optional) (default to 0)

    try:
        # Read comments on a visible post
        api_response = api_instance.list_post_comments(id, after=after)
        print("The response of MintMeApi->list_post_comments:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->list_post_comments: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Post ID | 
 **after** | **int**| Only IDs greater than this comment ID | [optional] [default to 0]

### Return type

[**List[PostComment]**](PostComment.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Visible comments |  -  |
**400** | Invalid id or after (INVALID_PARAMETER) |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | You cannot see this post (ACCESS_DENIED) |  -  |
**404** | Post not found (POST_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_product_orders**
> List[ShopOrder] list_product_orders(id)

List the orders of your product

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.shop_order import ShopOrder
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
    id = 56 # int | Product ID

    try:
        # List the orders of your product
        api_response = api_instance.list_product_orders(id)
        print("The response of MintMeApi->list_product_orders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->list_product_orders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Product ID | 

### Return type

[**List[ShopOrder]**](ShopOrder.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Purchases including delivered and refunded orders |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the product is missing (PRODUCT_NOT_FOUND) or finished (REWARD_UNAVAILABLE), or the order does not belong to this product (ORDER_NOT_FOUND). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_products**
> List[ShopProduct] list_products(name)

List the active products of your token

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.shop_product import ShopProduct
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
    name = 'name_example' # str | Token name with dashes or encoded spaces

    try:
        # List the active products of your token
        api_response = api_instance.list_products(name)
        print("The response of MintMeApi->list_products:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->list_products: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Token name with dashes or encoded spaces | 

### Return type

[**List[ShopProduct]**](ShopProduct.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Products that have not finished |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the product is missing (PRODUCT_NOT_FOUND) or finished (REWARD_UNAVAILABLE), or the order does not belong to this product (ORDER_NOT_FOUND). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_reward_links**
> List[RewardLink] list_reward_links(token=token, status=status, reference=reference, offset=offset, limit=limit)

List your rewards

Example: GET /dev/api/v2/auth/user/reward-links?token=MYTOKEN&status=active&offset=0&limit=50. Newest first, with the same fields as creation. Filter by token, status or reference. A link of a token you no longer own stays in your list. If status is cancelled and cancelledAt is null, the link is disabled but the return is not confirmed. Repeat DELETE for that link to finish the return. Once confirmed, cancelledAt gives the Unix time in seconds.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.reward_link import RewardLink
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
    token = 'MYTOKEN' # str |  (optional)
    status = 'status_example' # str |  (optional)
    reference = 'order-1234' # str |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 50 # int |  (optional) (default to 50)

    try:
        # List your rewards
        api_response = api_instance.list_reward_links(token=token, status=status, reference=reference, offset=offset, limit=limit)
        print("The response of MintMeApi->list_reward_links:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->list_reward_links: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **str**|  | [optional] 
 **status** | **str**|  | [optional] 
 **reference** | **str**|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**List[RewardLink]**](RewardLink.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Your rewards |  -  |
**400** | Invalid status, offset or limit |  -  |
**401** | Missing or invalid credentials |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_token_posts**
> List[TokenPost] list_token_posts(name, offset=offset, limit=limit)

List your token's posts, newest first

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.token_post import TokenPost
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
    name = 'name_example' # str | Token name with spaces or dashes
    offset = 0 # int | Posts to skip (optional) (default to 0)
    limit = 10 # int | Posts to return (optional) (default to 10)

    try:
        # List your token's posts, newest first
        api_response = api_instance.list_token_posts(name, offset=offset, limit=limit)
        print("The response of MintMeApi->list_token_posts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->list_token_posts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Token name with spaces or dashes | 
 **offset** | **int**| Posts to skip | [optional] [default to 0]
 **limit** | **int**| Posts to return | [optional] [default to 10]

### Return type

[**List[TokenPost]**](TokenPost.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Active posts |  -  |
**400** | MISSING_PARAMETER or INVALID_PARAMETER. The parameter field names the missing or invalid value. |  -  |
**401** | Missing or invalid credentials |  -  |
**404** | The token does not exist or is not yours. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_token_votes**
> List[TokenVote] list_token_votes(name, offset=offset, limit=limit)

List votes on a token you own

Open votes come first, newest first in each group. Increase offset by limit to get the next page.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.token_vote import TokenVote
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
    name = 'name_example' # str | Token name, with spaces encoded or replaced by dashes
    offset = 0 # int | Votes to skip (optional) (default to 0)
    limit = 10 # int | Votes per page (optional) (default to 10)

    try:
        # List votes on a token you own
        api_response = api_instance.list_token_votes(name, offset=offset, limit=limit)
        print("The response of MintMeApi->list_token_votes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->list_token_votes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Token name, with spaces encoded or replaced by dashes | 
 **offset** | **int**| Votes to skip | [optional] [default to 0]
 **limit** | **int**| Votes per page | [optional] [default to 10]

### Return type

[**List[TokenVote]**](TokenVote.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Votes and their results |  -  |
**400** | A required field is missing (MISSING_PARAMETER) or a value is invalid (INVALID_PARAMETER). The parameter field names it. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Visitor tokens from Sign in with MintMe cannot access this operation. Use your API keys instead. |  -  |
**404** | The vote does not exist or you do not own the token |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **mark_conversation_read**
> mark_conversation_read(id)

Mark all messages in a conversation as read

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
    id = 56 # int | Conversation ID

    try:
        # Mark all messages in a conversation as read
        api_instance.mark_conversation_read(id)
    except Exception as e:
        print("Exception when calling MintMeApi->mark_conversation_read: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Conversation ID | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Marked as read |  -  |
**400** | Missing or invalid parameter (MISSING_PARAMETER or INVALID_PARAMETER). id must be positive, after must be zero or higher, and body must contain non-whitespace text of at most 1000 characters. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | View-only sessions cannot change conversations |  -  |
**404** | Conversation does not exist or you are not a participant |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **mark_notifications_read**
> mark_notifications_read()

Mark all notifications as read on the website and in the API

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
        # Mark all notifications as read on the website and in the API
        api_instance.mark_notifications_read()
    except Exception as e:
        print("Exception when calling MintMeApi->mark_notifications_read: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | All notifications marked as read. No response body. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | View-only mode (ACCESS_DENIED) or a visitor token |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pay_bounty_applicant**
> pay_bounty_applicant(id, person_id)

Pay an accepted participant for finished work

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
    id = 56 # int | Bounty ID
    person_id = 56 # int | ID from the applicant list for this bounty

    try:
        # Pay an accepted participant for finished work
        api_instance.pay_bounty_applicant(id, person_id)
    except Exception as e:
        print("Exception when calling MintMeApi->pay_bounty_applicant: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Bounty ID | 
 **person_id** | **int**| ID from the applicant list for this bounty | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Participant paid once from the reserve |  -  |
**400** | INSUFFICIENT_BALANCE or REWARD_UNAVAILABLE. Contact support if the reserve could not be verified. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | You used a visitor token from Sign in with MintMe or the account is in view-only mode (ACCESS_DENIED). |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the bounty is missing (BOUNTY_NOT_FOUND) or finished and cannot be edited (REWARD_UNAVAILABLE), or the application was not found for this bounty (APPLICANT_NOT_FOUND). |  -  |
**409** | Application is still pending or already paid (INVALID_APPLICANT_STATE) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pay_contest**
> ContestDetails pay_contest(id, pay_contest_request)

Pay winners once after the deadline and recover unused tokens

Before paying, multiply prizeFee from GET by the number of selected entries for the total MINTME fee. Only visible entries can win. Unassigned prizes return to you.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.contest_details import ContestDetails
from mintme_api.models.pay_contest_request import PayContestRequest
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
    id = 56 # int | 
    pay_contest_request = mintme_api.PayContestRequest() # PayContestRequest | 

    try:
        # Pay winners once after the deadline and recover unused tokens
        api_response = api_instance.pay_contest(id, pay_contest_request)
        print("The response of MintMeApi->pay_contest:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->pay_contest: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **pay_contest_request** | [**PayContestRequest**](PayContestRequest.md)|  | 

### Return type

[**ContestDetails**](ContestDetails.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Winners, prizes and actual fee |  -  |
**400** | Invalid entries or duplicate places (INVALID_PARAMETER), or too little MINTME (INSUFFICIENT_BALANCE) |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Use both API key headers or an OAuth token from client_credentials. Visitor sign-in cannot access contests. View-only sessions cannot make changes. While your token is blocked, you can read contests but cannot create or edit them, hide or show entries, or pay winners. |  -  |
**404** | Contest missing (CONTEST_NOT_FOUND) or token not yours (TOKEN_NOT_FOUND) |  -  |
**409** | Still open, already settling, paid or expired (CONTEST_UNAVAILABLE), or balance busy (TOO_MANY_REQUESTS) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **place_batch_orders**
> List[BatchOrderResult] place_batch_orders(place_batch_orders_request)

Place batch orders on specific markets

A market order (marketPrice true) buys or sells what it can at once. We request cancellation of any unfilled part immediately, but it can still trade until cancellation is confirmed. Check status and filledAmount before placing a replacement order. Status cancelled means that remainingAmount was cancelled. When nothing can be filled, result is 12 and errorCode NOT_ENOUGH_ORDERS. Bonding curve tokens take only market orders: an order with a price is refused with errorCode INVALID_PARAMETER and nothing is traded. Wait at least 1 second between requests to place or cancel orders, even when switching between the two. A batch of up to 5 orders counts as one request. If you send a request too soon, the API returns 403 with errorCode TOO_MANY_REQUESTS. Wait 1 second and try again.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.batch_order_result import BatchOrderResult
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

[**List[BatchOrderResult]**](BatchOrderResult.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | One result per order, in the order of the request. A failed order does not stop the next ones, so check success of every result. |  -  |
**400** | Missing or invalid parameters, or the token is not deployed |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The account may not do this, or not now, for example because the request came too soon after the previous one |  -  |
**500** | Processing failed, for example because the trading engine did not answer. Unless errorCode gives another reason, an order may still have been placed or removed: check your orders before trying again. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **place_order**
> OrderResult place_order(order_request)

Place an order on a specific market

A market order (marketPrice true) buys or sells what it can at once. We request cancellation of any unfilled part immediately, but it can still trade until cancellation is confirmed. Check status and filledAmount before placing a replacement order. Status cancelled means that remainingAmount was cancelled. When nothing can be filled, result is 12 and errorCode NOT_ENOUGH_ORDERS. Bonding curve tokens take only market orders: an order with a price is refused with errorCode INVALID_PARAMETER and nothing is traded. Wait at least 1 second between requests to place or cancel orders, even when switching between the two. A batch of up to 5 orders counts as one request. If you send a request too soon, the API returns 403 with errorCode TOO_MANY_REQUESTS. Wait 1 second and try again.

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
**500** | Processing failed, for example because the trading engine did not answer. Unless errorCode gives another reason, an order may still have been placed or removed: check your orders before trying again. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **place_token_initial_orders**
> PlaceTokenInitialOrders201Response place_token_initial_orders(name, place_token_initial_orders_request)

Place the first sell offers

Offer equal amounts in 100 orders on an open market of a deployed ordinary token. Each offer must be worth at least $0.10.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.place_token_initial_orders201_response import PlaceTokenInitialOrders201Response
from mintme_api.models.place_token_initial_orders_request import PlaceTokenInitialOrdersRequest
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
    name = 'Moon-Cats' # str | 
    place_token_initial_orders_request = mintme_api.PlaceTokenInitialOrdersRequest() # PlaceTokenInitialOrdersRequest | 

    try:
        # Place the first sell offers
        api_response = api_instance.place_token_initial_orders(name, place_token_initial_orders_request)
        print("The response of MintMeApi->place_token_initial_orders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->place_token_initial_orders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**|  | 
 **place_token_initial_orders_request** | [**PlaceTokenInitialOrdersRequest**](PlaceTokenInitialOrdersRequest.md)|  | 

### Return type

[**PlaceTokenInitialOrders201Response**](PlaceTokenInitialOrders201Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Offers placed |  -  |
**400** | MISSING_PARAMETER, INVALID_PARAMETER, AMOUNT_TOO_SMALL, INSUFFICIENT_BALANCE, TOKEN_NOT_DEPLOYED, LIQUIDITY_TOKEN, MARKET_NOT_FOUND, INITIAL_ORDERS_EXIST, ORDER_FAILED or TOO_MANY_REQUESTS. For INITIAL_ORDERS_EXIST, cancel the remaining initial offers on this market first. For ORDER_FAILED check your open orders before retrying. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | ACCESS_DENIED, TRADING_DISABLED or TOO_MANY_REQUESTS. Wait between order requests, including cancellations. |  -  |
**404** | TOKEN_NOT_FOUND: no such token in your account |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **refund_product_order**
> ShopOrder refund_product_order(id, order_id)

Return the purchase price to the buyer

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.shop_order import ShopOrder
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
    id = 56 # int | Product ID
    order_id = 56 # int | Order ID for this product

    try:
        # Return the purchase price to the buyer
        api_response = api_instance.refund_product_order(id, order_id)
        print("The response of MintMeApi->refund_product_order:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->refund_product_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Product ID | 
 **order_id** | **int**| Order ID for this product | 

### Return type

[**ShopOrder**](ShopOrder.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Refunded order |  -  |
**400** | INSUFFICIENT_BALANCE, NOT_PROCESSED or EXECUTION_UNKNOWN. For EXECUTION_UNKNOWN contact support before retrying. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | View only (ACCESS_DENIED) |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the product is missing (PRODUCT_NOT_FOUND) or finished (REWARD_UNAVAILABLE), or the order does not belong to this product (ORDER_NOT_FOUND). |  -  |
**409** | Refund already started (REFUND_ALREADY_STARTED) or balance busy (NOT_PROCESSED) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **remove_bounty_applicant**
> remove_bounty_applicant(id, person_id)

Refuse an application or free an unpaid place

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
    id = 56 # int | Bounty ID
    person_id = 56 # int | ID from the applicant list for this bounty

    try:
        # Refuse an application or free an unpaid place
        api_instance.remove_bounty_applicant(id, person_id)
    except Exception as e:
        print("Exception when calling MintMeApi->remove_bounty_applicant: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Bounty ID | 
 **person_id** | **int**| ID from the applicant list for this bounty | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Removed without payment |  -  |
**400** | REWARD_UNAVAILABLE: the reserve could not be verified. Contact support before trying again. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | You used a visitor token from Sign in with MintMe or the account is in view-only mode (ACCESS_DENIED). |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND), the bounty is missing (BOUNTY_NOT_FOUND) or finished and cannot be edited (REWARD_UNAVAILABLE), or the application was not found for this bounty (APPLICANT_NOT_FOUND). |  -  |
**409** | Participant already paid (INVALID_APPLICANT_STATE) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **remove_discord_role_limit**
> remove_discord_role_limit(name, role_id)

Remove a balance limit without deleting the Discord role

Use both API keys. You can remove a saved limit even after the role was deleted on Discord. MintMe updates members' roles using the remaining limits.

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
    name = 'name_example' # str | Your token name
    role_id = 'role_id_example' # str | Discord role ID from getDiscordRoles

    try:
        # Remove a balance limit without deleting the Discord role
        api_instance.remove_discord_role_limit(name, role_id)
    except Exception as e:
        print("Exception when calling MintMeApi->remove_discord_role_limit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Your token name | 
 **role_id** | **str**| Discord role ID from getDiscordRoles | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Limit removed |  -  |
**400** | DISCORD_NOT_CONNECTED (includes connection address), DISCORD_ROLE_NOT_FOUND (unknown role or no limit) or DISCORD_ROLE_FORBIDDEN |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The account may not do this, or not now, for example because the request came too soon after the previous one |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND) |  -  |
**502** | Discord did not answer (DISCORD_UNAVAILABLE) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_tokens**
> List[SearchTokens200ResponseInner] search_tokens(search=search, offset=offset, limit=limit)

Find public tokens by the beginning of their name

Includes tokens not yet on a blockchain. Results are alphabetical and may be cached for one minute.

### Example


```python
import mintme_api
from mintme_api.models.search_tokens200_response_inner import SearchTokens200ResponseInner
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
    search = 'Moon' # str | Case-insensitive prefix. Leave empty for all public tokens. (optional)
    offset = 0 # int | Number of matches to skip (optional) (default to 0)
    limit = 10 # int |  (optional) (default to 10)

    try:
        # Find public tokens by the beginning of their name
        api_response = api_instance.search_tokens(search=search, offset=offset, limit=limit)
        print("The response of MintMeApi->search_tokens:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->search_tokens: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search** | **str**| Case-insensitive prefix. Leave empty for all public tokens. | [optional] 
 **offset** | **int**| Number of matches to skip | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 10]

### Return type

[**List[SearchTokens200ResponseInner]**](SearchTokens200ResponseInner.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Matching token names and page addresses |  -  |
**400** | Invalid search, offset or limit (INVALID_PARAMETER) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **send_conversation_message**
> PrivateMessage send_conversation_message(id, send_conversation_message_request)

Send a message in an existing conversation

The website's blocking rules, token requirements and notification settings apply.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.private_message import PrivateMessage
from mintme_api.models.send_conversation_message_request import SendConversationMessageRequest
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
    id = 56 # int | Conversation ID
    send_conversation_message_request = mintme_api.SendConversationMessageRequest() # SendConversationMessageRequest | 

    try:
        # Send a message in an existing conversation
        api_response = api_instance.send_conversation_message(id, send_conversation_message_request)
        print("The response of MintMeApi->send_conversation_message:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->send_conversation_message: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Conversation ID | 
 **send_conversation_message_request** | [**SendConversationMessageRequest**](SendConversationMessageRequest.md)|  | 

### Return type

[**PrivateMessage**](PrivateMessage.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Message sent |  -  |
**400** | Missing or invalid parameter (MISSING_PARAMETER or INVALID_PARAMETER). id must be positive, after must be zero or higher, and body must contain non-whitespace text of at most 1000 characters. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Either person has blocked the other (MESSAGE_BLOCKED), view only (ACCESS_DENIED) or too few tokens (INSUFFICIENT_BALANCE) |  -  |
**404** | Conversation does not exist or you are not a participant |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_discord_role_limit**
> SetDiscordRoleLimit200Response set_discord_role_limit(name, role_id, set_discord_role_limit_request)

Set or change the minimum balance for a Discord role

Use both API keys. Members receive the highest role they qualify for. Each limit must be unique for this token.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.set_discord_role_limit200_response import SetDiscordRoleLimit200Response
from mintme_api.models.set_discord_role_limit_request import SetDiscordRoleLimitRequest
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
    name = 'name_example' # str | Your token name
    role_id = 'role_id_example' # str | Discord role ID from getDiscordRoles
    set_discord_role_limit_request = mintme_api.SetDiscordRoleLimitRequest() # SetDiscordRoleLimitRequest | 

    try:
        # Set or change the minimum balance for a Discord role
        api_response = api_instance.set_discord_role_limit(name, role_id, set_discord_role_limit_request)
        print("The response of MintMeApi->set_discord_role_limit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->set_discord_role_limit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Your token name | 
 **role_id** | **str**| Discord role ID from getDiscordRoles | 
 **set_discord_role_limit_request** | [**SetDiscordRoleLimitRequest**](SetDiscordRoleLimitRequest.md)|  | 

### Return type

[**SetDiscordRoleLimit200Response**](SetDiscordRoleLimit200Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Saved limit |  -  |
**400** | Missing, invalid or duplicate requiredBalance, DISCORD_NOT_CONNECTED (includes connection address), DISCORD_ROLE_NOT_FOUND or DISCORD_ROLE_FORBIDDEN |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The account may not do this, or not now, for example because the request came too soon after the previous one |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND) |  -  |
**502** | Discord did not answer (DISCORD_UNAVAILABLE) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **unblock_conversation_participant**
> unblock_conversation_participant(id)

Unblock the other person in this conversation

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
    id = 56 # int | Conversation ID

    try:
        # Unblock the other person in this conversation
        api_instance.unblock_conversation_participant(id)
    except Exception as e:
        print("Exception when calling MintMeApi->unblock_conversation_participant: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Conversation ID | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The other person is not blocked, even if already unblocked |  -  |
**400** | Missing or invalid parameter (MISSING_PARAMETER or INVALID_PARAMETER). id must be positive, after must be zero or higher, and body must contain non-whitespace text of at most 1000 characters. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | View-only sessions cannot change conversations |  -  |
**404** | Conversation does not exist or you are not a participant |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **unlike_comment**
> unlike_comment(id)

Remove your like from a comment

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
    id = 56 # int | Comment ID

    try:
        # Remove your like from a comment
        api_instance.unlike_comment(id)
    except Exception as e:
        print("Exception when calling MintMeApi->unlike_comment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Comment ID | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Like removed or already absent |  -  |
**400** | Invalid id (INVALID_PARAMETER) |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Access denied (ACCESS_DENIED) |  -  |
**404** | Comment not found (COMMENT_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **unlike_post**
> unlike_post(id)

Remove your like from a post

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
    id = 56 # int | Post ID

    try:
        # Remove your like from a post
        api_instance.unlike_post(id)
    except Exception as e:
        print("Exception when calling MintMeApi->unlike_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| Post ID | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Like removed or already absent |  -  |
**400** | Invalid id (INVALID_PARAMETER) |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | Access denied (ACCESS_DENIED) |  -  |
**404** | Post not found (POST_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_notification_settings**
> update_notification_settings(request_body)

Change website or email preferences

Send one or more kinds and channels returned by GET settings. Set true to enable or false to disable. Other preferences and per-token mutes stay unchanged.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.update_notification_settings_request_value import UpdateNotificationSettingsRequestValue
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
    request_body = {"new_follower":{"website":false},"new_message":{"email":true}} # Dict[str, UpdateNotificationSettingsRequestValue] | 

    try:
        # Change website or email preferences
        api_instance.update_notification_settings(request_body)
    except Exception as e:
        print("Exception when calling MintMeApi->update_notification_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request_body** | [**Dict[str, UpdateNotificationSettingsRequestValue]**](UpdateNotificationSettingsRequestValue.md)|  | 

### Return type

void (empty response body)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Settings saved. No response body. |  -  |
**400** | INVALID_PARAMETER: empty settings, unknown kind, unsupported channel or non-boolean value. parameter names the invalid field. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | View-only mode (ACCESS_DENIED) or a visitor token |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_own_token**
> OwnedToken update_own_token(name, token_page_update)

Edit your token page

Send only the fields to change. An empty string removes a social link. For the website use website-confirmation. Rename or delete a token only on the site.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.owned_token import OwnedToken
from mintme_api.models.token_page_update import TokenPageUpdate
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
    name = 'Moon-Cats' # str | Use dashes or %20 for spaces
    token_page_update = mintme_api.TokenPageUpdate() # TokenPageUpdate | 

    try:
        # Edit your token page
        api_response = api_instance.update_own_token(name, token_page_update)
        print("The response of MintMeApi->update_own_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->update_own_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Use dashes or %20 for spaces | 
 **token_page_update** | [**TokenPageUpdate**](TokenPageUpdate.md)|  | 

### Return type

[**OwnedToken**](OwnedToken.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated token page |  -  |
**400** | Invalid or unsupported field. No changes were saved. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The token is blocked, the account is in view-only mode, or you used a visitor token from Sign in with MintMe. |  -  |
**404** | You do not own a token with this name |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **upload_token_image**
> UploadTokenImage201Response upload_token_image(name, purpose, file)

Upload a logo, cover or post image for your token

Send a finished image. A logo or cover replaces the previous one immediately. For a post, put the returned URL on its own line in the post text. This does not publish a post or change the logo or cover.

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.upload_token_image201_response import UploadTokenImage201Response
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
    name = 'Moon-Cats' # str | Token name. Use %20 or a dash for each space.
    purpose = 'purpose_example' # str | 
    file = None # bytes | Up to 4 MB. JPEG, PNG or WebP for all images, also BMP for logos and covers. Minimum width and height in pixels: logo 200 x 200, cover 1170 x 260, post 50 x 50.

    try:
        # Upload a logo, cover or post image for your token
        api_response = api_instance.upload_token_image(name, purpose, file)
        print("The response of MintMeApi->upload_token_image:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MintMeApi->upload_token_image: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| Token name. Use %20 or a dash for each space. | 
 **purpose** | **str**|  | 
 **file** | **bytes**| Up to 4 MB. JPEG, PNG or WebP for all images, also BMP for logos and covers. Minimum width and height in pixels: logo 200 x 200, cover 1170 x 260, post 50 x 50. | 

### Return type

[**UploadTokenImage201Response**](UploadTokenImage201Response.md)

### Authorization

[OAuthToken](../README.md#OAuthToken), [PrivateKey](../README.md#PrivateKey), [PublicKey](../README.md#PublicKey)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Image saved |  -  |
**400** | Missing purpose or file (MISSING_PARAMETER), unknown purpose, file too large, image too small or wrong format (INVALID_PARAMETER). In these cases the previous image stays in place. If the image passes these checks but MintMe cannot process or save it, you get INTERNAL_ERROR. |  -  |
**401** | Missing or invalid credentials |  -  |
**403** | The account is in view-only mode (ACCESS_DENIED), or you used a visitor token from Sign in with MintMe. Visitor tokens cannot upload images. |  -  |
**404** | You do not own this token (TOKEN_NOT_FOUND) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **withdraw**
> WithdrawRefused withdraw(withdraw_request)

Withdraw to specific address

### Example

* Bearer Authentication (OAuthToken):
* Api Key Authentication (PrivateKey):
* Api Key Authentication (PublicKey):

```python
import mintme_api
from mintme_api.models.withdraw_refused import WithdrawRefused
from mintme_api.models.withdraw_request import WithdrawRequest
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

[**WithdrawRefused**](WithdrawRefused.md)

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
**502** | The wallet service did not answer. Check your withdrawal history and confirm the first request was not accepted before trying again. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

