# ![Icon!](https://github.com/JKorf/OKX.Net/blob/358d31f58d8ee51fc234bff1940878a8d0ce5676/Okex.Net/Icon/icon.png "OKX.Net") OKX.Net

[![.NET](https://img.shields.io/github/actions/workflow/status/JKorf/OKX.Net/dotnet.yml?style=for-the-badge)](https://github.com/JKorf/OKX.Net/actions/workflows/dotnet.yml) ![License](https://img.shields.io/github/license/JKorf/OKX.Net?style=for-the-badge)
![Since](https://img.shields.io/badge/since-2023-brightgreen?style=for-the-badge)

[![Docs](https://img.shields.io/badge/Docs-OKX.Net-1b7f50?style=for-the-badge)](https://cryptoexchange.jkorf.dev/docs/exchange-clients?library=OKX.Net)

OKX.Net is strongly typed client library for accessing the [OKX REST and Websocket API](https://www.okx.com/docs-v5/en/).
## Features
* Response data is mapped to descriptive models
* Input parameters and response values are mapped to discriptive enum values where possible
* High performance
* Automatic websocket (re)connection management 
* Client side rate limiting 
* Client side order book implementation
* Support for managing different accounts
* Extensive logging
* Support for different environments
* Easy integration with other exchange client based on the CryptoExchange.Net base library
* Native AOT support

## Documentation

The [OKX.Net documentation](https://cryptoexchange.jkorf.dev/docs/exchange-clients?library=OKX.Net) is the main resource for installing, configuring, and using the library.

| Resource | Description |
|--|--|
| [Client guide](https://cryptoexchange.jkorf.dev/docs/exchange-clients?library=OKX.Net) | Installation, REST and WebSocket clients, authentication, dependency injection, error handling, and advanced features |
| [Examples](https://cryptoexchange.jkorf.dev/docs/exchange-clients/examples?library=OKX.Net) | Common REST and WebSocket operations |
| [API reference](https://cryptoexchange.jkorf.dev/docs/exchange-clients/reference?library=OKX.Net) | Client interfaces, methods, and properties |
| [Shared API guide](https://cryptoexchange.jkorf.dev/docs/shared-api) | Common interfaces and models for working with multiple exchanges |

## Benchmark
Performance is a core focus. For a benchmark comparing OKX.Net performance to CCXT and OKX.Api, see [docs/okx-net-benchmark.md](docs/okx-net-benchmark.md).

## Supported Frameworks
The library is targeting both `.NET Standard 2.0` and `.NET Standard 2.1` for optimal compatibility, as well as the latest dotnet versions to use the latest framework features.

|.NET implementation|Version Support|
|--|--|
|.NET Core|`2.0` and higher|
|.NET Framework|`4.6.1` and higher|
|Mono|`5.4` and higher|
|Xamarin.iOS|`10.14` and higher|
|Xamarin.Android|`8.0` and higher|
|UWP|`10.0.16299` and higher|
|Unity|`2018.1` and higher|

## Install the library

### NuGet 
[![NuGet version](https://img.shields.io/nuget/v/JK.OKX.net.svg?style=for-the-badge)](https://www.nuget.org/packages/JK.OKX.Net)  [![Nuget downloads](https://img.shields.io/nuget/dt/JK.OKX.Net.svg?style=for-the-badge)](https://www.nuget.org/packages/JK.OKX.Net)

	dotnet add package JK.OKX.Net
	
### GitHub packages
OKX.Net is available on [GitHub packages](https://github.com/JKorf/OKX.Net/pkgs/nuget/JK.OKX.Net). You'll need to add `https://nuget.pkg.github.com/JKorf/index.json` as a NuGet package source.

### Download release
[![GitHub Release](https://img.shields.io/github/v/release/JKorf/OKX.Net?style=for-the-badge&label=GitHub)](https://github.com/JKorf/OKX.Net/releases)

The NuGet package files are added along side the source with the latest GitHub release which can found [here](https://github.com/JKorf/OKX.Net/releases).

## How to use
*Basic request:* 

```csharp
// Get the ETH/USDT ticker via rest request
var restClient = new OKXRestClient();
var tickerResult = await restClient.UnifiedApi.ExchangeData.GetTickerAsync("ETH-USDT");
var lastPrice = tickerResult.Data.LastPrice;
```
	
*Place order:*
```csharp
var restClient = new OKXRestClient(opts => {
	opts.ApiCredentials = new OKXCredentials("APIKEY", "APISECRET", "PASS");
});

// Place Limit order to buy 10 long contracts of ETH/USD at 2000
var orderResult = await restClient.UnifiedApi.Trading.PlaceOrderAsync(
    "ETH-USD-SWAP",
    OrderSide.Buy,
    OrderType.Limit,
    quantity: 10m,
    price: 2000,
    positionSide: PositionSide.Long,
    tradeMode: TradeMode.Cross
    );
```

*WebSocket subscription:* 

```csharp
// Subscribe to ETH/USDT ticker updates via the websocket API
var socketClient = new OKXSocketClient();
var tickerSubscriptionResult = socketClient.UnifiedApi.ExchangeData.SubscribeToTickerUpdatesAsync("ETH-USDT", (update) =>
{
	var lastPrice = update.Data.LastPrice;
});
```

**Note that for European clients the environment should be updated to Europe like so:**
```csharp
// With DI
services.AddOKX(options =>
{
    options.Environment = OKXEnvironment.Europe;
});

// Or when constructing client
var client = new OKXRestClient(options => 
{
    options.Environment = OKXEnvironment.Europe;
});
```


For more examples and explanations, continue with the [OKX.Net documentation](https://cryptoexchange.jkorf.dev/docs/exchange-clients?library=OKX.Net) or browse the [compilable repository examples](https://github.com/JKorf/OKX.Net/tree/main/Examples).

## AI / LLM documentation

- [Consumer skill](.claude/skills/okx-net/SKILL.md): library usage and API references.
- [Repository development](AGENTS.md): implementation and validation instructions.
- [Documentation index](llms.txt): local discovery links.
- [Compilable examples](Examples/ai-friendly/): complete consumer programs.

## Shared / unified API

The CryptoExchange.Net [Shared API V2](https://cryptoexchange.jkorf.dev/docs/shared-api) provides exchange-agnostic interfaces and models for common operations such as retrieving tickers, order books and balances, placing orders, and subscribing to market updates.

V2 uses a strict interface per capability. The `SharedApi` property on each API surface therefore exposes only the operations or subscriptions that surface actually supports. `IOKXSharedApiClient` groups the exchange's Shared API surfaces for dependency injection and runtime capability lookup.

### Access a strict capability

```csharp
using OKX.Net.Clients;
using CryptoExchange.Net.SharedApis;

using var restClient = new OKXRestClient();
IGetTickerRest tickerClient = restClient.UnifiedApi.SharedApi;

var symbol = new SharedSymbol(TradingMode.Spot, "ETH", "USDT");
var result = await tickerClient.GetTickerAsync(
    new GetTickerRequest(symbol));

if (!result.Success)
{
    Console.WriteLine(result.Error);
    return;
}

Console.WriteLine(result.Data.LastPrice);
```

The request and response models belong to `CryptoExchange.Net.SharedApis`, so the same operation can accept another exchange's `IGetTickerRest` implementation. When using dependency injection, inject `IOKXSharedApiClient` to access all of the exchange's Shared API surfaces or inject a capability such as `IGetTickerRest` directly. Use `GetCapability` on the aggregate when the operation, transport, or trading mode is selected at runtime.

## CryptoExchange.Net
OKX.Net is based on the [CryptoExchange.Net](https://github.com/JKorf/CryptoExchange.Net) base library. Other exchange API implementations based on the CryptoExchange.Net base library are available and follow the same logic.

CryptoExchange.Net also provides [shared access to different exchange APIs](https://cryptoexchange.jkorf.dev/docs/shared-api).

|Exchange|Repository|Nuget|
|--|--|--|
|Aster|[JKorf/Aster.Net](https://github.com/JKorf/Aster.Net)|[![Nuget version](https://img.shields.io/nuget/v/JKorf.Aster.net.svg?style=flat-square)](https://www.nuget.org/packages/JKorf.Aster.Net)|
|Binance|[JKorf/Binance.Net](https://github.com/JKorf/Binance.Net)|[![Nuget version](https://img.shields.io/nuget/v/Binance.net.svg?style=flat-square)](https://www.nuget.org/packages/Binance.Net)|
|BingX|[JKorf/BingX.Net](https://github.com/JKorf/BingX.Net)|[![Nuget version](https://img.shields.io/nuget/v/JK.BingX.net.svg?style=flat-square)](https://www.nuget.org/packages/JK.BingX.Net)|
|Bitfinex|[JKorf/Bitfinex.Net](https://github.com/JKorf/Bitfinex.Net)|[![Nuget version](https://img.shields.io/nuget/v/Bitfinex.net.svg?style=flat-square)](https://www.nuget.org/packages/Bitfinex.Net)|
|Bitget|[JKorf/Bitget.Net](https://github.com/JKorf/Bitget.Net)|[![Nuget version](https://img.shields.io/nuget/v/JK.Bitget.net.svg?style=flat-square)](https://www.nuget.org/packages/JK.Bitget.Net)|
|Bitstamp|[JKorf/Bitstamp.Net](https://github.com/JKorf/Bitstamp.Net)|[![Nuget version](https://img.shields.io/nuget/v/Bitstamp.Net.svg?style=flat-square)](https://www.nuget.org/packages/Bitstamp.Net)|
|Bitunix|[JKorf/Bitunix.Net](https://github.com/JKorf/Bitunix.Net)|[![Nuget version](https://img.shields.io/nuget/v/Bitunix.Net.svg?style=flat-square)](https://www.nuget.org/packages/Bitunix.Net)|
|Bitvavo|[JKorf/Bitvavo.Net](https://github.com/JKorf/Bitvavo.Net)|[![Nuget version](https://img.shields.io/nuget/v/JKorf.Bitvavo.Net.svg?style=flat-square)](https://www.nuget.org/packages/JKorf.Bitvavo.Net)|
|BloFin|[JKorf/BloFin.Net](https://github.com/JKorf/BloFin.Net)|[![Nuget version](https://img.shields.io/nuget/v/BloFin.net.svg?style=flat-square)](https://www.nuget.org/packages/BloFin.Net)|
|Bybit|[JKorf/Bybit.Net](https://github.com/JKorf/Bybit.Net)|[![Nuget version](https://img.shields.io/nuget/v/Bybit.net.svg?style=flat-square)](https://www.nuget.org/packages/Bybit.Net)|
|Coinbase|[JKorf/Coinbase.Net](https://github.com/JKorf/Coinbase.Net)|[![Nuget version](https://img.shields.io/nuget/v/JKorf.Coinbase.Net.svg?style=flat-square)](https://www.nuget.org/packages/JKorf.Coinbase.Net)|
|CoinGecko|[JKorf/CoinGecko.Net](https://github.com/JKorf/CoinGecko.Net)|[![Nuget version](https://img.shields.io/nuget/v/CoinGecko.net.svg?style=flat-square)](https://www.nuget.org/packages/CoinGecko.Net)|
|CoinW|[JKorf/CoinW.Net](https://github.com/JKorf/CoinW.Net)|[![Nuget version](https://img.shields.io/nuget/v/CoinW.net.svg?style=flat-square)](https://www.nuget.org/packages/CoinW.Net)|
|Crypto.com|[JKorf/CryptoCom.Net](https://github.com/JKorf/CryptoCom.Net)|[![Nuget version](https://img.shields.io/nuget/v/CryptoCom.net.svg?style=flat-square)](https://www.nuget.org/packages/CryptoCom.Net)|
|DeepCoin|[JKorf/DeepCoin.Net](https://github.com/JKorf/DeepCoin.Net)|[![Nuget version](https://img.shields.io/nuget/v/DeepCoin.net.svg?style=flat-square)](https://www.nuget.org/packages/DeepCoin.Net)|
|Gate.io|[JKorf/GateIo.Net](https://github.com/JKorf/GateIo.Net)|[![Nuget version](https://img.shields.io/nuget/v/GateIo.net.svg?style=flat-square)](https://www.nuget.org/packages/GateIo.Net)|
|HTX|[JKorf/HTX.Net](https://github.com/JKorf/HTX.Net)|[![Nuget version](https://img.shields.io/nuget/v/JKorf.HTX.Net.svg?style=flat-square)](https://www.nuget.org/packages/JKorf.HTX.Net)|
|HyperLiquid|[JKorf/HyperLiquid.Net](https://github.com/JKorf/HyperLiquid.Net)|[![Nuget version](https://img.shields.io/nuget/v/HyperLiquid.Net.svg?style=flat-square)](https://www.nuget.org/packages/HyperLiquid.Net)|
|Kraken|[JKorf/Kraken.Net](https://github.com/JKorf/Kraken.Net)|[![Nuget version](https://img.shields.io/nuget/v/KrakenExchange.net.svg?style=flat-square)](https://www.nuget.org/packages/KrakenExchange.Net)|
|Kucoin|[JKorf/Kucoin.Net](https://github.com/JKorf/Kucoin.Net)|[![Nuget version](https://img.shields.io/nuget/v/Kucoin.net.svg?style=flat-square)](https://www.nuget.org/packages/Kucoin.Net)|
|LBank|[JKorf/LBank.Net](https://github.com/JKorf/LBank.Net)|[![Nuget version](https://img.shields.io/nuget/v/LBank.net.svg?style=flat-square)](https://www.nuget.org/packages/LBank.Net)|
|Lighter|[JKorf/Lighter.Net](https://github.com/JKorf/Lighter.Net)|[![Nuget version](https://img.shields.io/nuget/v/JKorf.Lighter.net.svg?style=flat-square)](https://www.nuget.org/packages/JKorf.Lighter.Net)|
|Mexc|[JKorf/Mexc.Net](https://github.com/JKorf/Mexc.Net)|[![Nuget version](https://img.shields.io/nuget/v/JK.Mexc.net.svg?style=flat-square)](https://www.nuget.org/packages/JK.Mexc.Net)|
|Pionex|[JKorf/Pionex.Net](https://github.com/JKorf/Pionex.Net)|[![Nuget version](https://img.shields.io/nuget/v/Pionex.net.svg?style=flat-square)](https://www.nuget.org/packages/Pionex.Net)|
|Polymarket|[JKorf/Polymarket.Net](https://github.com/JKorf/Polymarket.Net)|[![Nuget version](https://img.shields.io/nuget/v/Polymarket.net.svg?style=flat-square)](https://www.nuget.org/packages/Polymarket.Net)|
|Tapbit|[JKorf/Tapbit.Net](https://github.com/JKorf/Tapbit.Net)|[![Nuget version](https://img.shields.io/nuget/v/Tapbit.net.svg?style=flat-square)](https://www.nuget.org/packages/Tapbit.Net)|
|Toobit|[JKorf/Toobit.Net](https://github.com/JKorf/Toobit.Net)|[![Nuget version](https://img.shields.io/nuget/v/Toobit.net.svg?style=flat-square)](https://www.nuget.org/packages/Toobit.Net)|
|Upbit|[JKorf/Upbit.Net](https://github.com/JKorf/Upbit.Net)|[![Nuget version](https://img.shields.io/nuget/v/JKorf.Upbit.net.svg?style=flat-square)](https://www.nuget.org/packages/JKorf.Upbit.Net)|
|Weex|[JKorf/Weex.Net](https://github.com/JKorf/Weex.Net)|[![Nuget version](https://img.shields.io/nuget/v/Weex.net.svg?style=flat-square)](https://www.nuget.org/packages/Weex.Net)|
|WhiteBit|[JKorf/WhiteBit.Net](https://github.com/JKorf/WhiteBit.Net)|[![Nuget version](https://img.shields.io/nuget/v/WhiteBit.net.svg?style=flat-square)](https://www.nuget.org/packages/WhiteBit.Net)|
|XT|[JKorf/XT.Net](https://github.com/JKorf/XT.Net)|[![Nuget version](https://img.shields.io/nuget/v/XT.net.svg?style=flat-square)](https://www.nuget.org/packages/XT.Net)|

## Discord
[![Nuget version](https://img.shields.io/discord/847020490588422145?style=for-the-badge)](https://discord.gg/MSpeEtSY8t)  
A Discord server is available [here](https://discord.gg/MSpeEtSY8t). Feel free to join for discussion and/or questions around the CryptoExchange.Net and implementation libraries.

## Supported functionality

### Unified API
|API|Supported|Location|
|--|--:|--|
|Trading Account Rest|✓|`restClient.UnifiedApi.Account`|
|Trading Account Websocket|✓|`socketClient.UnifiedApi.Account`|
|Order Book Trade Rest|✓|`restClient.UnifiedApi.Trading`|
|Order Book Trade Websocket|✓|`socketClient.UnifiedApi.Trading`|
|Order Book Algo Trading Rest|✓|`restClient.UnifiedApi.Trading`|
|Order Book Algo Trading Websocket|✓|`socketClient.UnifiedApi.Trading`|
|Order Book Grid Trading Rest|x||
|Order Book Grid Trading Websocket|x||
|Order Book Signal Trading Rest|x||
|Order Book Recurring Buy Rest|x||
|Order Book Recurring Buy Websocket|x||
|Order Book Copy Trading Rest|x||
|Order Book Copy Trading Websocket|x||
|Order Book Market Data Rest|✓|`restClient.UnifiedApi.ExchangeData`|
|Order Book Market Data Websocket|✓|`socketClient.UnifiedApi.ExchangeData`|
|Block Trading|X||
|Spread Trading|X||
|Public Data Rest|✓|`restClient.UnifiedApi.ExchangeData`|
|Public Data Websocket|✓|`socketClient.UnifiedApi.ExchangeData`|
|Trading Statistics|✓|`restClient.UnifiedApi.ExchangeData`|
|Funding Account Rest|✓|`restClient.UnifiedApi.Account`|
|Funding Account Websocket|✓|`socketClient.UnifiedApi.Account`|
|Sub-Account|✓|`restClient.UnifiedApi.SubAccounts`|
|Financial Product|X||
|Affiliate|X||
|Status Rest|✓|`restClient.UnifiedApi.ExchangeData`|
|Status Websocket|✓|`socketClient.UnifiedApi.ExchangeData`|

### Broker API
|API|Supported|Location|
|--|--:|--|
|Trading Account Rest|X||

## Support the project
Any support is greatly appreciated.

### Referal
If you do not yet have an account please consider using this referal link to sign up:  
[Link](https://okx.com/join/48046699)

### Donate
Make a one time donation in a crypto currency of your choice. If you prefer to donate in a different currency or network send me a message.
   
**USDT (TRX)**  TKigKeJPXZYyMVDgMyXxMf17MWYia92Rjd

### Sponsor
Alternatively, sponsor me on Github using [Github Sponsors](https://github.com/sponsors/JKorf). 

## Disclaimer

OKX.Net is developed with care, and efforts are made to address issues as they’re discovered. Bugs can still occur. To the extent permitted by applicable law, no responsibility is accepted for any loss of funds arising from use of the library.

OKX.Net may include a default client reference on supported order requests. OKX may use this reference to provide compensation that supports ongoing development and maintenance. The reference serves as attribution at no additional cost to you.

## Release notes
* Version 5.12.0 - 17 Dec 2026
    * Updated CryptoExchange.Net to v13.9.0
    * Updated Shared API implementations to Lazy to reduce overhead when not used
    * Updated SharedApi GetFundingRateHistoryAsync mapping to use RealizedRate

* Version 5.11.0 - 08 Dec 2026
    * Updated CryptoExchange.Net to v13.6.0
    * Added Shared API SubscribeIncrementalOrderBookOptions implementation
    * Added OKXClientOrderBookFactory and IClientOrderBookFactory DI service
    * Updated default Shared API order book limits to the max available limit
    * Fixed Shared API user trade pagination

* Version 5.10.0 - 27 Nov 2026
    * Updated CryptoExchange.Net to v13.4.0
    * Preserve per-order rejection details in single-order REST responses
    * Fixed Shared API GetAssetAsync not marked as Authenticated
    * Fixed some socket message routing issues
    * Fixed some Europe x-perps symbol mapping in shared API

* Version 5.9.0 - 17 Nov 2026
    * Updated CryptoExchange.Net to v13.3.0
    * Updated clientOrderId parameter serialized name to algoClOrdId in PlaceAlgoOrderAsync
    * Updated CancelAlgoOrderAsync error response parsing

* Version 5.8.0 - 23 Oct 2026
    * Updated CryptoExchange.Net to v13.2.2
    * Fixed exception in Shared GetTickersAsync/GetAllTickersAsync implementation

* Version 5.7.0 - 05 Oct 2026
    * Updated Socket connection addresses for all environment from 8443 to 443
    * Added UsDemo environment
    * Fixed missing EuropeDemo in OKXEnvironment.All

* Version 5.6.0 - 30 Sep 2026
    * Updated CryptoExchange.Net to V13.1.0

* Version 5.5.0 - 24 Sep 2026
    * Updated CryptoExchange.Net to v13.0.0
    * Shared APIs
      * Added SharedApi V2 support
      * Added `.SharedApi` property to clients
      * Added `(I)OKXSharedApiClient` containing all V2 SharedApi references
      * Added `SharedApi` to `OKXOptions` to provide SharedApi related options
      * See https://cryptoexchange.jkorf.dev/docs/shared-api?sharedApiVersion=v2 for more info about the V2 update and https://github.com/JKorf/CryptoExchange.Net/blob/master/docs/SHARED_API_V2_MIGRATION.md for migrating from V1
      * SharedApi V1 will still be supported 
    * Rate limiting
      * Added rate limit admission callback to client options to allow rate limit admission ruling on request definition
      * Added `WithRateLimitAdmissionAsync` to client to allow rate limit admission ruling on a specific request
      * Update rate limit safety margin logic
      * Fixed some rate limit calculation issues
    * Request coalescing
      * Sending identical public GET requests on the same client at the same time will only send a single request to the server and use the same response
      * Coalescing is enabled by default and can be disabled with the `RequestCoalescingEnabled` client option
    * Added FeeGroups to OKXFeeRate response model
    * Added UnifiedApi.Account.GetNonTradableAssetsAsync endpoint

* Version 5.4.0 - 21 Aug 2026
    * Updated to CryptoExchange.Net v12.5.0
    * Added Shared ISpotOrderManagementSocketClient, IFuturesOrderManagementSocketClient implementations
    * Added LowerPriceLimitPercentage, UpperPriceLimitPercentage to SharedSpotSymbol mapping
    * Added LowerPriceLimitPercentage, UpperPriceLimitPercentage to SharedFuturesSymbol mapping
    * Fixed WebSocket queries error response mapping

* Version 5.3.2 - 12 Aug 2026
    * Fixed Shared GetIndexPriceKlinesAsync calling MarkPrice klines endpoint
    * Fixed Shared GetOpenInterestAsync not correctly using XPerp symbol when SharedApiEuropeUseXPerps is enabled
    * Fixed Shared GetFuturesTickerAsync error when SharedApiEuropeUseXPerps is enabled
    * Fixed Shared GetFuturesTickersAsync not correctly mapping to Futures instrument type when SharedApiEuropeUseXPerps is enabled

* Version 5.3.1 - 29 Jul 2026
    * Fixed Shared API futures trade quantities incorrect notation

* Version 5.3.0 - 29 Jul 2026
    * Updated CryptoExchange.Net to version 12.4.0
    * Added calculation of AveragePrice on Shared order models if data is available and AveragePrice is not set
    * Added DebuggerDisplay attributes to Result models
    * Added AveragePrice property to SharedQuantity model
    * Added RpiMinLevel, RpiMinPriceBand to OKXInstrument model
    * Added missing UTC KlineInterval values. Updated Shared API logic to use UTC intervals
    * Updated SharedFuturesTicker, SharedSpotTicker, SharedTrade and SharedKline to use SharedOrderQuantity for volumes/quantities
    * Renamed ELP to RPI, added Chase to AdvancedOrderType enum

* Version 5.2.0 - 21 Jul 2026
    * Updated CryptoExchange.Net to v12.2.0 
    * Added SpotSymbolCatalog to Shared ISpotSymbolRestClient interface
    * Added FuturesSymbolCatalog to Shared IFuturesSymbolRestClient interface
    * Added BaseAssetType, BaseAssetSubType, QuoteAssetType and QuoteAssetSubType to GetSymbolsRequest model
    * Added DisplayName to SharedSpotSymbol and SharedFuturesSymbol models
    * Added BaseAssetType, BaseAssetSubType, QuoteAssetType and QuoteAssetSubType to SharedSpotSymbol and SharedFuturesSymbol models
    * Added DebuggerDisplay attributes to Shared models
    * Updated websocket event handlers to handle all items in array instead of first
    * Fixed Shared websocket order updates labeling filled quantity as base asset instead of contracts

* Version 5.1.0 - 09 Jul 2026
    * Updated CryptoExchange.Net to v12.1.0
    * Added Us environment
    * Added EuropeDemo environment
    * Added CollateralRestricted to OKXDiscountInfo model
    * Added PreviousFundingTime to OKXFundingRate model
    * Added BuyApr, SellApr and Discount to OKXOptionSummary
    * Added PriceLimitPercentage, InitialPriceLimitPercentage, MaxPlatformOpenInterestLimit, MaxPriceLimitCap and UpcomingChanges to OKXInstrument model
    * Added custodyType parameter to restClient.UnifiedApi.Account.GetFundingBillHistoryAsync endpoint
    * Updated FundingBillType enum values
    * Fixed OKXDeliveryExerciseHistory Symbol deserialization
    * Removed NextFundingRate from OKXFundingRate model

* Version 5.0.2 - 30 Jun 2026
    * Fixed symbol name mapping for XPerps in Europe environment

* Version 5.0.1 - 30 Jun 2026
    * Fixed Shared GetFuturesSymbolsAsync failing if underlying type is not set

* Version 5.0.0 - 29 Jun 2026
    * Result types:
      * (Web)CallResult types are replaced by HttpResult, WebSocketResult and QueryResult with the same logic
      * WebSocketResult and QueryResult now return additional info for websocket operations
      * Updated result types to record type
      * Removed implicit result type conversion to bool, `if (result)` no longer works, instead use `if (result.Success)`
      * Fixed result object nullability hinting, for example Data might be null if Success isn't checked for true
    * Clients:
      * Added ToString overrides on base API types
      * Added Exchange property on BaseApiClient
      * Added ApiCredentials property on Api clients
      * Updated ILogger source from client name to topic specific client name
      * Removed logging from client creation
      * Fixed issue in SocketApiClient.GetSocketConnection causing requests to always wait the full max 10 seconds when there was a reconnecting socket
    * Shared APIs:
      * Added missing dedicated option types
      * Added Discover method on ISharedClient interface, returning info on supported capabilities and operations
      * Added ResetStaticExchangeParameters method on ExchangeParameters
      * Added Status property to SharedWithdrawal model
      * Added TradingModes property to SharedBalance model
      * Added support for Europe environment XPerps when using Shared APIs by setting SharedApiEuropeUseXPerps in the client options
      * Updated Shared ExchangeParameters parameter names to be case insensitive
      * Updated code comments
      * Replaced ExchangeResult with ExchangeCallResult type
      * Removed TradingMode from the response model, only maintained on models where it makes sense
      * Fixed futures symbols cache overwriting when using different trading modes
    * Added async streaming on UserDataTracker items with StreamUpdatesAsync
    * Added cancellation token support to UserDataTracker starting
    * Added SupportedEnvironments property to PlatformInfo
    * Added Clear() method on UserClientProvider to clear all cached clients
    * Added setter to OKXExchange.RateLimiter to allow custom rate limit settings
    * Various small performance improvements
    * Fixed websocket connection attempts counting towards rate limit even when server could not be reached
