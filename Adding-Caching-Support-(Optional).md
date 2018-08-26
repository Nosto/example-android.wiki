If you want to enable caching, Apollo comes with three levels of caching. Read more about caching here <https://github.com/apollographql/apollo-android>. Now we have the OkHttp Client and Cache, we can construct the Apollo client object.

```
apolloClient = ApolloClient.builder()
        .serverUrl(BASE_URL)
        .okHttpClient(okHttpClient)
        .normalizedCache(normalizedCacheFactory, cacheKeyResolver)
        .build();
```
