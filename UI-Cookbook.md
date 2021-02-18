
This cookbook provides additional information on how to use `UI SDK`.
Comparing to Docs, it contains more advanced code snippets with explanations

#### Summary

* [Setup](#setup)
  * [Initialize SDK](#initialize-sdk)
  * [Connect User](#connect-user)
* [List of Channels](#list-of-channels)
  * [Creating Layout](#creating-layout)
  * [Binding View Model](#binding-view-model)
  * [Creating Custom View Model Factory](#creating-custom-view-model-factory)
  * [Other Customizations](#other-customizations)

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
val client = ChatClient.Builder(apiKey = "apiKey", appContext = applicationContext)
    .logLevel(ChatLogLevel.ALL)
    .build()

val domain = ChatDomain.Builder(client = client, appContext = applicationContext)
    .offlineEnabled()
    .build()

val ui = ChatUI.Builder(appContext = applicationContext).build()
```
Every _Builder_ expose multiple methods that allow different SDK configuration.

### Connect User
The next step is connecting the user:
```kotlin
val user = User(
    id = "bender",
    extraData = mutableMapOf(
        "name" to "Bender",
        "image" to "https://bit.ly/321RmWb",
    ),
)

ChatClient.instance().connectUser(user = user, token = "userToken")
    .enqueue { result ->
        if (result.isSuccess) {
            // Handle success
        } else {
            // Handle error
        }
    }
```
For more detailed examples see [[Low-Level-Client Cookbook]].

## List of Channels
The SDK provides two views: _ChannelListHeaderView_ and _ChannelListView_ which works best together to display the channel's list and other useful information.

### Creating Layout
### Binding View Model
### Creating Custom View Model Factory
### Other Customizations