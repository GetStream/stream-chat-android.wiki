
This cookbook provides additional information on how to use `UI SDK`.
Comparing to Docs, it contains more advanced code snippets with explanations

#### Summary

* [Setup](#setup)
  * [Initialize SDK](#initialize-sdk)
  * [Connect User](#connect-user)
* [Channel List](#channel-list)
  * [Creating Layout](#creating-layout)
  * [Binding View Models](#binding-view-models)
  * [Handling Channel Actions](#handling-channel-actions)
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

## Channel List
The SDK provides two views: _ChannelListHeaderView_ and _ChannelListView_ which works best together to display the channel's list and other useful information.

### Creating Layout
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    >

    <io.getstream.chat.android.ui.channel.list.header.ChannelListHeaderView
        android:id="@+id/channelListHeaderView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        />

    <io.getstream.chat.android.ui.channel.list.ChannelListView
        android:id="@+id/channelListView"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:layout_marginTop="8dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/channelListHeaderView"
        />

</androidx.constraintlayout.widget.ConstraintLayout>
```
### Binding View Models
The Android SDK comes together with view models for view components which are responsible for providing all necessary data. You need to do two things to connect a particular view with its view model:
```kotlin
// Step 1: Create ViewModels
val channelListHeaderViewModel: ChannelListHeaderViewModel by viewModels()
val channelListFactory: ChannelListViewModelFactory = ChannelListViewModelFactory(
    filter = Filters.and(
        Filters.eq("type", "messaging"),
        Filters.`in`("members", listOf(ChatDomain.instance().currentUser.id)),
    ),
    sort = QuerySort.desc(Channel::lastUpdated),
    limit = 30
)
val channelListViewModel: ChannelListViewModel by viewModels { channelListFactory }

// Step 2: Bind views with view models
channelListHeaderViewModel.bindView(channelListHeaderView, viewLifecycleOwner)
channelListViewModel.bindView(channelListView, viewLifecycleOwner)
```
This is how default channel list should look like:
| Light Mode | Dark Mode |
| --- | --- |
|<img width="300" alt="Screenshot 2021-02-18 at 09 24 21" src="https://user-images.githubusercontent.com/17440581/108333708-877aaf00-71d1-11eb-9998-1a68e1b8fe63.png">|<img width="300" alt="Screenshot 2021-02-18 at 09 23 59" src="https://user-images.githubusercontent.com/17440581/108333703-85b0eb80-71d1-11eb-8fb0-551dd5065587.png">|

From that point, _ChannelListHeaderView_ will be able to display the current user avatar as well as online status, while _ChannelListView_ will display different channels view states, as well as channel's pagination, which will be handled automatically.
_ChannelListViewModelFactory_ allows customizing _filter_ and _sort_ options. You can find more about possible options [here](https://getstream.io/chat/docs/android/query_channels/?language=java#common-filters-by-use-case).

### Handling Channel Actions
_ChannelListHeaderView_ and _ChannelListView_ comes with a set of channel actions out of the box. Actions on _ChannelListView_ items are available on swipe. You can:
* See current user avatar
* See current user online status
* See channel members
* Delete the channel if you have sufficient permissions
* Leave the channel if it's a group channel

| Light Mode | Dark Mode |
| --- | --- |
|<img width="300" alt="Screenshot 2021-02-18 at 11 25 14" src="https://user-images.githubusercontent.com/17440581/108343344-1ee4ff80-71dc-11eb-9914-6dac8670f4d1.png">|<img width="300" alt="Screenshot 2021-02-18 at 11 25 43" src="https://user-images.githubusercontent.com/17440581/108343348-20162c80-71dc-11eb-9dc5-43fff7c860c9.png">|

There are some actions (e.g. clicking on the current user avatar, member, channel, or _Viewing Info_) that require additional handling:
```kotlin
channelListHeaderView.setOnActionButtonClickListener {
    // Handle Action Button Click
}
channelListHeaderView.setOnUserAvatarClickListener {
    // Handle User Avatar Click
}
channelListView.setChannelItemClickListener { channel ->
    // Handle Channel Click
}
channelListView.setChannelInfoClickListener { channel ->
    // Handle Channel Info Click 
}
channelListView.setUserClickListener { user ->
    // Handle Member Click 
}
```

### Creating Custom View Model Factory
### Other Customizations