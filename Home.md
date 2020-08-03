## Possible API Errors

```js
data: { message: 'size is too accurate. Smallest unit is 0.00000001' }
data: { message: 'size is too small. Minimum size is 0.10000000' }
data: { message: 'Insufficient funds' }
data: { message: 'NotFound' }
```

- Error Handling: https://github.com/coinbase/coinbase-pro-trading-toolkit/blob/e95c76eb43bda1fd86379612644a79b02948c17a/src/core/Trader.ts#L122-L126

Get limits from:
- `await this.apiClient.get<Currency[]>(resource)`
- https://docs.pro.coinbase.com/#the-status-channel
- `getProducts`