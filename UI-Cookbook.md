
This cookbook provides additional information on how to use `UI Components` SDK.
Comparing to Docs, it contains more advanced code snippets with explanations

#### Summary

* [Setup](#setup)
  * [Initialize SDK](#initialize-sdk)
  * [Connect User](#connect-user)

---

Didn't find what you were looking for? Open an [issue in our repo](https://github.com/GetStream/stream-chat-android/issues) and suggest a new topic!

---

## Setup
The Android SDK enables you to build any type of chat or messaging experience for Android. It consists of 3 major components:
* Client: The client handles all API calls and receives events
* Offline: The offline lib stores the data, implements optimistic UI updates, handles network failures, and exposes LiveData or StateFlow objects that make it easy to build your own UI on top of
* UI: The UI package includes view models and custom views for common things like a channel list, message list, message input, etc.

### Initialize SDK
As a first step, you need to initialize each of the SDK components. Most of the times, this will happen only once in the _Application_ class:
```kotlin
val client = ChatClient.Builder(apiKey, context)
    .logLevel(ChatLogLevel.ALL)
    .build()

val domain = ChatDomain.Builder(client, user, context)
    .offlineEnabled()
    .build()

val ui = ChatUI.Builder(context).build()
```
Every _Builder_ expose multiple methods that allow different SDK configuration.

### Connect User
The next step is connecting the user:
```kotlin
ChatClient.instance().connectUser(chatUser, user.token)
    .enqueue { connectionData ->
        if (connectionData.isSuccess) {
            // Handle success
        } else {
           // Handle error
        }
    }
```
For more detailed examples see [[Low-Level-Client Cookbook]].