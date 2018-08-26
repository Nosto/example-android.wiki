Now we have the Apollo dependencies added and codegen working, let’s wire up everything and make our first GraphQL network call.

In this sample application, Nosto's GraphQL endpoint at https://api.nosto.com/v1/graphql is being used. Accessing Nosto's APIs requires that each request use a basic-authentication header.



Apollo uses [OkHTTP](http://square.github.io/okhttp/) as its networking client. OkHttp requires that you create what are known as "interceptors". These interceptors can mutate outbound requests.

```java
OkHttpClient okHttpClient = new OkHttpClient.Builder()
        .addInterceptor(logging)
        .build();
```

Once Apollo client is built, the same client can be reused for all your network requests including non-GraphQL requests.
