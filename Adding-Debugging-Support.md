When consuming Nosto's GraphQL API, it is important that your test queries and mutations do not affect the data in Nosto account.

For this reason, Nosto allows adding a header called `X-Nosto-Ignore` to requests. When this header is detected, the GraphQL endpoints work normally but the data is excluded from statistics, etc.

This interceptor simply checks whether the build is a debug one and if so, adds the aforementioned header.

```java
package com.nosto.graphql.request.interceptors;

import android.support.annotation.NonNull;

import com.nosto.graphql.BuildConfig;

import java.io.IOException;

import okhttp3.Interceptor;
import okhttp3.Request;
import okhttp3.Response;

public class DebugModeInterceptor implements Interceptor {

    @Override
    public Response intercept(@NonNull Chain chain) throws IOException {
        Request original = chain.request();
        if (BuildConfig.DEBUG) {
            Request.Builder builder = original.newBuilder()
                    .method(original.method(), original.body())
                    .addHeader("X-Nosto-Ignore", "True");
            return chain.proceed(builder.build());
        } else {
            return chain.proceed(original);
        }
    }
}
```