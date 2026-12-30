# coingecko-api

Helm chart for [get-crypto-prices](https://github.com/CharlesJUDITH/get-crypto-prices), a cached CoinGecko price API, with its Redis.

```
helm upgrade --install coingecko-api . -f stakelab-values.yaml --set redis.password=<password>
```

A Redis password is required. Instead of `redis.password`, you can set:

- `redis.existingSecret`: the name of a secret that has a `redis-password` key
- `redis.allowEmptyPassword=true`: run Redis without a password

To use your own Redis, set `redis.enabled=false`, `coingeckoApi.redisHost` and its password as above.
