Let’s explore how we can consume GraphQL API's on Android. Although there are multiple client libraries for the web, so far there is only one GraphQL client for Android [Apollo](https://github.com/apollographql/apollo-android).

[Apollo Android](https://github.com/apollographql/apollo-android) is a GraphQL client that makes consuming a GraphQL API easy. It has 2 main components:

- Apollo Codegen, this component is a Gradle plugin to generate code like ButterKnife, Apollo Codegen generates Java models from standard GraphQL queries at compile time.
- Networking/Caching, the other component of Apollo android is the networking and caching piece, this takes care of all the network communication with your GraphQL API, parsing the response to correct model, enabling you to pass dynamic data to your GraphQL queries and response caching.

![screenshot_1535269742](https://user-images.githubusercontent.com/327432/44626131-29322580-a920-11e8-9bda-3a05c784be3f.png)

