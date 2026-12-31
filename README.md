# Approov Package for Android

> **Beta.** This package is pre-release code. Do not use it in a production app before you speak to Approov.

![Java](https://img.shields.io/badge/Java-8%2B-007396?logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-minSdk%2023-3DDC84?logo=android&logoColor=white)
![Maven](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.approov.io%2Fio%2Fapproov%2Fservice.android%2Fmaven-metadata.xml&logo=apachemaven&logoColor=white&label=Maven)
![Approov SDK](https://img.shields.io/badge/Approov%20SDK-3.7.0-0a7bbb)
![Message Signing](https://img.shields.io/badge/Message%20Signing-RFC%209421-1f6feb)

This package is the client API of [Approov](https://www.approov.io) for Android apps. It works with OkHttp (and Retrofit or Ktor on OkHttp), `HttpsURLConnection`, Volley, gRPC and Cronet, including react-native-nitro-fetch.

Initialize it with your Approov config string. Then each request that your app sends to a protected domain carries an Approov token and message signatures. The token is a signed JWT. It shows that the request came from a genuine, unmodified copy of your app on a device that passed Approov's checks. Your backend checks it to decide whether to accept the request.

The package also validates the TLS connection to each protected domain. It uses the certificate public keys configured for the domain, or else the [Managed Trust Roots](https://docs.approov.io/security-configuration/dynamic-pinning/#managed-trust-roots) that Approov maintains for your account.

## BEFORE YOU START

You need:

* an Approov account, trial or paid, and its [config string](#your-config-string)
* your API domains [added to Approov](https://docs.approov.io/getting-started/add-api-domains/). These are your protected domains.

Then:

1. [Add the dependency and the Gradle plugin](#adding-the-dependency).
2. [Initialize](#initializing) `ApproovService` with your config string.
3. [Make your requests](#making-requests) as you do now. The Gradle plugin protects them.
4. [Look in the debug log](ADVANCED.md#diagnostics) to see that each request carries a token.
5. [Register your app and check tokens on your backend](#next-steps). Until your backend checks the token, your API is not protected.

Optional features are in [ADVANCED.md](ADVANCED.md). Every public class and method is in [REFERENCE.md](REFERENCE.md).

## ADDING THE DEPENDENCY

Add the package to the dependencies of your app module, and apply the `io.approov.gradle` plugin after `com.android.application`. The plugin protects the networking clients that your app builds. The package, the plugin and the Approov SDK are in the Approov Maven repository, not on Maven Central or the Gradle Plugin Portal. Add the Approov repository to `pluginManagement` and to your repositories:

```groovy
// settings.gradle
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
        maven {
            url = uri("https://maven.approov.io")
            content { includeGroupByRegex("io\\.approov.*") }
        }
    }
}
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://maven.approov.io")
            content { includeGroupByRegex("io\\.approov.*") }
        }
    }
}

// app/build.gradle
plugins {
    id 'com.android.application'
    id 'io.approov.gradle' version '3.7.2-beta.1'
}
dependencies {
    implementation 'io.approov:service.android:3.7.2-beta.1'
}
```

The plugin and the library must have the same version, or the build fails. The plugin needs Android Gradle Plugin 8.6 or later (React Native 0.76 and later), and JDK 17 or later to run the build. The [plugin README](approov-gradle-plugin/README.md) shows the `buildscript` form.

The package replaces the per-stack packages `io.approov:service.okhttp`, `io.approov:service.httpsurlconn`, `io.approov:service.volley` and `io.approov:service.grpc`.

The package supports Android 6.0 (API level 23) and later. Add these permissions to your app manifest:

```xml
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
```

The Approov SDK's manifest sets `android:label="@string/app_name"`. If your app's label is a literal or another resource, the manifest merge fails with `Attribute application@label value=(...) ... is also present at [io.approov:approov-android-sdk:3.7.0]`. To keep your label:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">
    <application
        android:label="My App"
        tools:replace="android:label">
```

The package ships its own R8 rules, so a minified app needs no Approov rules of its own.

### OkHttp

The Approov SDK makes its own calls with OkHttp, so the package brings OkHttp 5.3.2 at run time, through the OkHttp BOM. The BOM moves every OkHttp artifact in your app to the same version, and an app that asks for a later OkHttp keeps it. If your code uses OkHttp types, `ApproovOkHttp` included, declare OkHttp in your app. If your app compiles Kotlin, it needs Kotlin 2.1 or later. To stay on OkHttp 4, see [OkHttp version](ADVANCED.md#okhttp-version).

Volley, gRPC and Cronet come from your app, at the versions it declares.

## INITIALIZING

Initialize `ApproovService` once, in the `onCreate` method of your `Application` class:

```kotlin
// your Approov config string, from your onboarding email or "approov sdk -getConfigString"
ApproovService.initialize(applicationContext, "<your-approov-config-string>")
// configuration calls go here, for example ApproovService.setTokenHeader("Authorization", "Bearer ")
```

<details>
<summary>Java</summary>

```java
ApproovService.initialize(getApplicationContext(), "<your-approov-config-string>");
```
</details>

A request that your app sends before `initialize` goes out without Approov protection. Make your configuration calls straight after `initialize`, because a setting applies only to requests that the package processes after the call (see [initialize, then configure](ADVANCED.md#initialize-then-configure)).

If the config string is damaged, `initialize` throws `IllegalArgumentException`, and the app crashes at startup unless you catch it. See [Handling a failed initialize](ADVANCED.md#handling-a-failed-initialize).

### Your config string

Your config string is in your onboarding email. You can also get it at any time from the Approov CLI:

```sh
approov sdk -getConfigString
```

It looks like `#your-account#p6nZ...=`. It is the same for every app in your account, and it is not a secret. The whole value must reach the app unchanged, including its punctuation.

## MAKING REQUESTS

Build your clients as you do now. The Gradle plugin protects them at build time. It rewrites these call sites, so that the objects they make are protected:

* `OkHttpClient.Builder.build()`. Retrofit and Ktor on OkHttp are protected when you give them that client.
* `URL.openConnection()`, for `HttpsURLConnection`
* `Volley.newRequestQueue(context)`, the single-argument form
* `new CronetEngine.Builder(context)` and `provider.createBuilder()`, also in react-native-nitro-fetch. Cronet needs a native provider (see [Cronet](ADVANCED.md#cronet)).
* in a React Native app, React Native's own networking, which includes `fetch` and `XMLHttpRequest`

The plugin does not protect `new OkHttpClient()`, `URL.openStream()`, Retrofit without `client(...)`, gRPC, or a client that a library builds, other than the React Native and react-native-nitro-fetch cases above. Nothing detects an unprotected client at runtime. So after each build, read the weave report, `build/outputs/approov/weave-<variant>.txt`. It warns about each site that the plugin could not protect. [The Gradle plugin](ADVANCED.md#the-gradle-plugin) has the details.

A gRPC channel always needs protection by hand, and so does a client that the plugin cannot reach. See [Protecting a client by hand](ADVANCED.md#protecting-a-client-by-hand).

### What each request carries

Each request to a protected domain carries:

* the Approov token, in the `Approov-Token` header
* the `Approov-Status` header, with the result of the attestation
* your [secure strings](ADVANCED.md#secure-strings), over `https`
* the `install` and `account` message signatures, and a `Content-Digest` of the body when the package can read it

If the app cannot get a token, for example with no network, the request still goes out by default. It then carries only the `Approov-Status` header, and your backend decides. The package sends requests to all other domains unchanged. See [What each request carries](ADVANCED.md#what-each-request-carries).

## CUSTOMIZING THE BEHAVIOUR

[ADVANCED.md](ADVANCED.md) explains how to change the defaults:

* [Service mutators](ADVANCED.md#service-mutators). `ApproovServiceMutator.CLOSE_FAILURE`, or a mutator of your own, fails a request in the app when the token fetch fails.
* [Message signing](ADVANCED.md#message-signing). Choose the signatures and what they cover, or call `ApproovService.disableMessageSigning()`.
* [Header names](ADVANCED.md#header-names), [secure strings](ADVANCED.md#secure-strings), [token binding](ADVANCED.md#token-binding) and [excluded URLs](ADVANCED.md#excluding-urls)
* [Handling a failed initialize](ADVANCED.md#handling-a-failed-initialize) and [initializing from a bundled approov.config](ADVANCED.md#initializing-from-a-bundled-approovconfig)
* [Networking stacks](ADVANCED.md#networking-stacks), [protecting a client by hand](ADVANCED.md#protecting-a-client-by-hand) and [diagnostics](ADVANCED.md#diagnostics)

## NEXT STEPS

1. [Register your app's signing certificate](https://docs.approov.io/getting-started/add-app-signing-certificates/#add-an-android-signing-certificate).
2. [Check tokens and signatures on your backend](https://docs.approov.io/getting-started/integrate-backend/). This is the step that protects your API.
3. [Go live](https://docs.approov.io/getting-started/go-live/). Monitor first, then let your backend reject requests without a valid token.

To report a security issue, see [SECURITY.md](SECURITY.md).

## UPGRADING FROM 3.5.x

Read the [changelog](CHANGELOG.md) for the full list of changes, and test your app and backend together.

### What your backend receives

* Every protected request carries the new `Approov-Status` header, and the install and account signatures.
* By default, a failed token fetch sends the request with that header and no token header. Your backend must accept this case and decide.
* A failed secure string fetch puts its status in place of the placeholder, and the request goes ahead. 3.5.x threw an exception.
* A secrets-only API (`-noApproovToken`) gets its secure strings again.

### Code changes

* The coordinates change to `io.approov:service.android`, and the Java packages to `io.approov.service.android` and its `okhttp`, `httpsurlconn`, `volley`, `grpc` and `cronet` adapters. The message signing helpers are in `io.approov.util.universal.sig`.
* The entry points change, for example `ApproovOkHttp.getOkHttpClient()` in place of `ApproovService.getOkHttpClient()`.
* By default, a failed token fetch no longer fails the request. For the 3.5.x token decisions and exception types, install `ApproovServiceMutator.CLOSE_FAILURE`.
* Message signing is on by default, and is not a mutator. Remove the `ApproovMessageSigning` mutator. To send unsigned requests, call `ApproovService.disableMessageSigning()`.
* `isInitialized()` is replaced by `isApproovServiceEnabled()` and `isApproovProtectionEnabled()`.
* `prefetch`, `warmTokenCache`, `setUseApproovStatusIfNoToken`, `setProceedOnNetworkFail`, `ApproovVolley.newRequestQueue` and the secure string helpers are removed. Leave a placeholder in the URL or header, and the package substitutes it on every stack. [REFERENCE.md](REFERENCE.md#removed-in-370) lists the replacements.
* `setInstallAttrsInToken` is renamed `setInstallAttributes`. `getMessageSignature` is a deprecated alias of `getAccountMessageSignature`.
* `addExclusionURLRegex` with an invalid regular expression now throws `IllegalArgumentException`.
* `ApproovUrlConnection.addApproov(conn)` is deprecated, and its connection no longer follows redirects. Use `conn = ApproovUrlConnection.addApproovToConnection(conn)` or the Gradle plugin.
* `initialize` never resets configuration. If the SDK throws, its own exception reaches your code.

## LICENSE

This package is licensed under the [MIT License](LICENSE). It uses the Approov SDK, which is proprietary software of Approov Ltd and is not covered by the MIT License. See [NOTICE](NOTICE).
