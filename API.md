# CryptoCompare
Prices are obtained using [CryptoCompare] API.

Detailed information on how to get urls for different crypto currency prices are given in their [API] page.

## Implementation
Currently the url below is used to get USD prices for Bitcoin, Etherium, and Litecoin using Coinbase exchange.

Below is an example to make an API call, get JSON response and get coin prices.
```javascript
var url = 'https://min-api.cryptocompare.com/data/pricemulti?fsyms=BTC,ETH,LTC&tsyms=USD&e=Coinbase'
var xhr = new XMLHttpRequest();
xhr.open("GET", url, false);
xhr.send();

var prices = JSON.parse(xhr.responseText);
var btc2usd = prices.BTC.USD;
var eth2usd = prices.ETH.USD;
var ltc2usd = prices.LTC.USD;
```

[CryptoCompare]: https://www.cryptocompare.com/
[API]: https://www.cryptocompare.com/api/