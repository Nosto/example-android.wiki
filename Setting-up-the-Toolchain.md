Now we know what is GraphQL and how Apollo Android works let’s see how we can integrate Apollo in our Android app.

Create an empty Android project if you don’t already have one. 

#### Project Level Changes

Now in your project level `build.gradle` file add this line

```groovy
classpath 'com.apollographql.apollo:apollo-gradle-plugin:0.5.0'
```

this should be placed after `com.android.tools.` Now open your app's `build.gradle` and add this line on top

```groovy
apply plugin: 'com.apollographql.android'
```

this should go below `com.android.application`.

If you want to use Apollo for your Kotlin project, add apollo plugin before you Kotlin plugin. With these 2 dependencies, we've added automatic code generation to our build toolchain.

#### Module Level Changes

In your module-level `build.gradle` add the following two dependencies using the given lines:

```groovy
implementation 'com.apollographql.apollo:apollo-runtime:0.5.0'
implementation "com.apollographql.apollo:apollo-android-support:0.5.0"
```

These two decencies now allow you execute GraphQL queries and pulls in OKHttp for the web requests.