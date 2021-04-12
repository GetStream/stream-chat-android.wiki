
This cookbook provides additional information on how to use `UI SDK`.
Comparing to [Docs](https://getstream.io/chat/docs/android/?language=kotlin), it contains more advanced code snippets with explanations

#### Summaryc

* [Setup](#setup)
  * [Initialize SDK](#initialize-sdk)
  * [Connect User](#connect-user)
* [Channel List](#channel-list)
  * [Creating Layout](#creating-layout)
  * [Binding View Models](#binding-view-models)
  * [Handling Channel Actions](#handling-channel-actions)
  * [Customizations](#customizations)
    * [Changing Channel List View Style](#changing-channel-list-view-style)
    * [Changing Channel List View Components](#changing-channel-list-view-components)
  * [Creating Custom View Holder Factory](#creating-custom-view-holder-factory)
* [Chat View](#chat-view)
  * [Creating Chat Layout](#creating-chat-layout)
  * [Binding Chat View Models](#binding-chat-view-models)
  * [Handling Chat Actions](#handling-chat-actions)
  * [Chat Customizations](#chat-customizations)
    * [Changing Components](#changing-components)
    * [Changing Message Input View](#changing-message-input-view)
    * [Changing Messages Style Using XML](#changing-messages-style-using-xml)
    * [Changing Messages Style Programmatically](#changing-messages-style-programmatically)
  * [Creating Custom Message List View Holder Factory](#creating-custom-message-list-view-holder-factory)
* [Suggestion List View](#suggestion-list-view)
  * [Connecting Suggestion List View With Message Input View](#connecting-suggestion-list-view-with-message-input-view)
* [Mention List View](#mention-list-view)
  * [Binding Mention List View With View Model](#adding-mention-list-view-and-binding-with-view-model)
  * [Handling Mention List View Actions](#handling-mention-list-view-actions)
* [Search View](#search-view)
  * [Creating Search View Layout](#creating-search-view-layout)
  * [Binding Search View Components](#binding-search-view-components)
* [Attachment Gallery](#attachment-gallery)
  * [Navigating To Attachment Gallery](#navigating-to-attachment-gallery)
* [Global Customization](#global-customization)
  * [Global View Style Customization](#global-view-style-customization)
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

val domain = ChatDomain.Builder(applicationContext, client)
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
For more detailed examples see [Client Cookbook](https://github.com/GetStream/stream-chat-android/wiki/Client-Cookbook).

## Channel List
The SDK provides two views: _ChannelListHeaderView_ and _ChannelListView_ which work best together to display the channel and other useful information.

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

From that point, _ChannelListHeaderView_ will be able to display the current user avatar as well as online status, while _ChannelListView_ will display different channels view states, as well as the channel's pagination, which will be handled automatically.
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
The full list of available listeners is available [here (ChannelListHeaderView)](https://getstream.github.io/stream-chat-android/stream-chat-android-ui-components/stream-chat-android-ui-components/io.getstream.chat.android.ui.channel.list.header/-channel-list-header-view/index.html) and [here (ChannelListView)](https://getstream.github.io/stream-chat-android/stream-chat-android-ui-components/stream-chat-android-ui-components/io.getstream.chat.android.ui.channel.list/-channel-list-view/index.html).

### Customizations
Both views give a possibility to configure its components either by code and attributes. You can find the full list of available methods [here](https://getstream.github.io/stream-chat-android/stream-chat-android-ui-components/stream-chat-android-ui-components/io.getstream.chat.android.ui.channel.list/-channel-list-view/index.html) the list of attributes [here](https://github.com/GetStream/stream-chat-android/blob/develop/stream-chat-android-ui-components/src/main/res/values/attrs_channel_list_header_view.xml) and [here](https://github.com/GetStream/stream-chat-android/blob/main/stream-chat-android-ui-components/src/main/res/values/attrs_channel_list_view.xml).
In addition, _ChannelListView_ allows changing its style programmatically. You can find a list of supported properties [here](https://getstream.github.io/stream-chat-android/stream-chat-android-ui-components/stream-chat-android-ui-components/io.getstream.chat.android.ui.channel.list/-channel-list-view-style/index.html).
#### Changing Channel List View Style
Let's make an example and modify _ChannelListViewStyle_ programmatically. We want to change the title text appearance, some default icons, and colors, and disable some options:

| Before | After |
| --- | --- |
|<img width="325" alt="Screenshot 2021-04-02 at 11 28 10" src="https://user-images.githubusercontent.com/17440581/113403216-92b32400-93a6-11eb-83ef-666f25d4bcea.png">|<img width="325" alt="Screenshot 2021-04-02 at 11 21 50" src="https://user-images.githubusercontent.com/17440581/113402656-a4e09280-93a5-11eb-859c-6445043fdf9f.png">|

In order to achieve such effect we need to provide custom _TransformStyle.channelListStyleTransformer_:
```kotlin
TransformStyle.channelListStyleTransformer = StyleTransformer { defaultStyle ->
    defaultStyle.copy(
        optionsEnabled = false,
        foregroundLayoutColor = Color.LTGRAY,
        indicatorReadIcon = ContextCompat.getDrawable(requireContext(), R.drawable.stream_ui_ic_clock)!!,
        channelTitleText = TextStyle(
            color = Color.WHITE,
            size = resources.getDimensionPixelSize(R.dimen.stream_ui_text_large),
        ),
        lastMessageText = TextStyle(
            size = resources.getDimensionPixelSize(R.dimen.stream_ui_text_small),
        ),
        unreadMessageCounterBackgroundColor = Color.BLUE,
    )
}
```
NOTE: The transformer should be set before the view is rendered to make sure that the new style was applied.

#### Changing Channel List View Components
Let's make an example and create a custom layout in which _ChannelListHeaderView_ won't contain _ActionButton_ and _ChannelListView_ will have a custom loading view with a shimmer effect:

| Light Mode | Dark Mode |
| --- | --- |
|<img width="300" alt="Screenshot 2021-02-18 at 11 36 23" src="https://user-images.githubusercontent.com/17440581/108346797-10004c00-71e0-11eb-813b-c807067eb146.png">|<img width="300" alt="Screenshot 2021-02-18 at 11 36 03" src="https://user-images.githubusercontent.com/17440581/108346793-0f67b580-71e0-11eb-97f1-1adb99d92443.png">|

Assuming that we have the setup similar to previous steps, we have to do the following steps:
1. Add Shimmer dependency
```groovy
implementation "com.facebook.shimmer:shimmer:0.5.0"
```
2. Add _shape_shimmer.xml_ into _drawable_ folder:
```xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="rectangle"
    >
    <solid android:color="#CCCCCC" />
    <corners android:radius="20dp" />
</shape>
```
3. Add a single row layout - _item_loading_view.xml_ into _layout_ folder:
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="64dp"
    >

    <View
        android:id="@+id/avatarPlaceholder"
        android:layout_width="40dp"
        android:layout_height="40dp"
        android:layout_marginStart="8dp"
        android:background="@drawable/shape_shimmer"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        />

    <View
        android:id="@+id/titlePlaceholder"
        android:layout_width="80dp"
        android:layout_height="16dp"
        android:layout_gravity="center"
        android:layout_marginStart="8dp"
        android:layout_marginEnd="8dp"
        android:background="@drawable/shape_shimmer"
        app:layout_constraintStart_toEndOf="@id/avatarPlaceholder"
        app:layout_constraintTop_toTopOf="@id/avatarPlaceholder"
        />

    <View
        android:id="@+id/subtitlePlaceholder"
        android:layout_width="0dp"
        android:layout_height="16dp"
        android:layout_gravity="center"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:background="@drawable/shape_shimmer"
        app:layout_constraintBottom_toBottomOf="@id/avatarPlaceholder"
        app:layout_constraintEnd_toStartOf="@+id/datePlaceholder"
        app:layout_constraintStart_toEndOf="@id/avatarPlaceholder"
        />

    <View
        android:id="@+id/datePlaceholder"
        android:layout_width="40dp"
        android:layout_height="16dp"
        android:layout_gravity="center"
        android:layout_marginStart="16dp"
        android:layout_marginEnd="8dp"
        android:background="@drawable/shape_shimmer"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@id/subtitlePlaceholder"
        app:layout_constraintTop_toTopOf="@id/subtitlePlaceholder"
        />

    <View
        android:id="@+id/separator"
        android:layout_width="0dp"
        android:layout_height="1dp"
        android:layout_gravity="center"
        android:background="@drawable/shape_shimmer"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        />

</androidx.constraintlayout.widget.ConstraintLayout>
```
4. Create final loading view with shimmer effect. Let's call it _channel_list_loading_view_:
```xml
<?xml version="1.0" encoding="utf-8"?>
<com.facebook.shimmer.ShimmerFrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/loadingViewContainer"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_marginTop="64dp"
    app:shimmer_auto_start="true"
    app:shimmer_base_color="#CCCCCC"
    app:shimmer_colored="true"
    app:shimmer_highlight_color="#FFFFFF"
    >

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical"
        >

        <include layout="@layout/item_loading_view" />

        <include layout="@layout/item_loading_view" />

        <include layout="@layout/item_loading_view" />

        <include layout="@layout/item_loading_view" />

        <include layout="@layout/item_loading_view" />

        <include layout="@layout/item_loading_view" />

    </LinearLayout>

</com.facebook.shimmer.ShimmerFrameLayout>
``` 
5. Modify _ChannelListHeaderView_'s attributes:
```xml
    <io.getstream.chat.android.ui.channel.list.header.ChannelListHeaderView
        android:id="@+id/channelListHeaderView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:streamUiShowActionButton="false"
        />
```
6. Change _ChannelListView_'s loading view:
```kotlin
// Inflate loading view
val loadingView = LayoutInflater.from(context).inflate(R.layout.channel_list_loading_view, channelListView)
// Set loading view
channelListView.setLoadingView(loadingView, FrameLayout.LayoutParams(MATCH_PARENT, MATCH_PARENT))
```

### Creating Custom View Holder Factory
_ChannelListView_ provides a mechanism for completely changing the default view holders, as well as introducing different types of views. All you need to do is to provide your own _ChannelListItemViewHolderFactory_. Let's make an example that displays the channel's photo, name, and member count:

<img width="300" alt="Screenshot 2021-02-18 at 12 07 30" src="https://user-images.githubusercontent.com/17440581/108349150-f0b6ee00-71e2-11eb-9422-aab8434cbcd7.png">

In order to achieve such effect, we need to do the following steps. We are going to use _View Binding_ to simplify things:
1. Create _custom_channel_list_item.xml_ layout:
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="64dp"
    >

    <io.getstream.chat.android.ui.avatar.AvatarView
        android:id="@+id/avatarView"
        style="@style/StreamUiChannelListAvatarStyle"
        android:layout_marginVertical="12dp"
        android:layout_marginStart="8dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        />

    <TextView
        android:id="@+id/nameTextView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:ellipsize="end"
        android:singleLine="true"
        android:textAppearance="@style/StreamUiTextAppearance.BodyBold"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toStartOf="@id/membersCountTextView"
        app:layout_constraintHorizontal_chainStyle="spread_inside"
        app:layout_constraintStart_toEndOf="@+id/avatarView"
        app:layout_constraintTop_toTopOf="parent"
        />

    <TextView
        android:id="@+id/membersCountTextView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginHorizontal="8dp"
        android:textAllCaps="false"
        android:textColor="#7A7A7A"
        android:textSize="14sp"
        android:textStyle="normal"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@id/nameTextView"
        app:layout_constraintTop_toTopOf="parent"
        />

</androidx.constraintlayout.widget.ConstraintLayout>
```
2. Add _plurals_ entry to _strings.xml_
```xml
    <plurals name="members_count">
        <item quantity="one">%1d Member</item>
        <item quantity="other">%1d Members</item>
    </plurals>
```
3. Create custom view holder and view holder factory
```kotlin
    class CustomChannelListItemViewHolderFactory : ChannelListItemViewHolderFactory() {
        override fun createChannelViewHolder(parentView: ViewGroup): BaseChannelListItemViewHolder {
            return CustomChannelViewHolder(parentView, listenerContainer.channelClickListener)
        }
    }

    class CustomChannelViewHolder(
        parent: ViewGroup,
        private val channelClickListener: ChannelListView.ChannelClickListener,
        private val binding: CustomChannelListItemBinding = CustomChannelListItemBinding.inflate(
            LayoutInflater.from(parent.context),
            parent,
            false
        ),
    ) : BaseChannelListItemViewHolder(binding.root) {

        private lateinit var channel: Channel

        init {
            binding.root.setOnClickListener { channelClickListener.onClick(channel) }
        }

        override fun bind(channel: Channel, diff: ChannelListPayloadDiff) {
            this.channel = channel

            binding.apply {
                avatarView.setChannelData(channel)
                nameTextView.text = channel.getDisplayName(itemView.context)
                membersCountTextView.text = itemView.context.resources.getQuantityString(
                    R.plurals.members_count,
                    channel.members.size,
                    channel.members.size
                )
            }
        }
    }
```
4. Set custom view holder factory
```kotlin
channelListView.setViewHolderFactory(CustomChannelListItemViewHolderFactory())
```

## Chat View
The SDK provides multiple views which combined together helps to create a chat experience out of the box. This section will show how to combine and customize _MessageListHeaderView_, _MessageListView_, and _MessageInputView_:

### Creating Chat Layout
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    >

    <io.getstream.chat.android.ui.message.list.header.MessageListHeaderView
        android:id="@+id/messagesHeaderView"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        />

    <io.getstream.chat.android.ui.message.list.MessageListView
        android:id="@+id/messageListView"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:layout_marginHorizontal="0dp"
        android:clipToPadding="false"
        app:layout_constraintBottom_toTopOf="@+id/messageInputView"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/messagesHeaderView"
        />

    <io.getstream.chat.android.ui.message.input.MessageInputView
        android:id="@+id/messageInputView"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/messageListView"
        />

</androidx.constraintlayout.widget.ConstraintLayout>
```

### Binding Chat View Models
Just like other components, those three views come together with view models which are responsible for providing all necessary data for its views. However, unlike the other view models, they require some additional setup to pass information between different chat components:
```kotlin
// Create view models
val factory: MessageListViewModelFactory = MessageListViewModelFactory(cid = "channelType:channelId")
val messageListHeaderViewModel: MessageListHeaderViewModel by viewModels { factory }
val messageListViewModel: MessageListViewModel by viewModels { factory }
val messageInputViewModel: MessageInputViewModel by viewModels { factory }

// Bind view models
messageListHeaderViewModel.bindView(messageListHeaderView, viewLifecycleOwner)
messageListViewModel.bindView(messageListView, viewLifecycleOwner)
messageInputViewModel.bindView(messageInputView, viewLifecycleOwner)

// Let both message list header and message input know when we open a thread
messageListViewModel.mode.observe(this) { mode ->
    when (mode) {
        is MessageListViewModel.Mode.Thread -> {
            messageListHeaderViewModel.setActiveThread(mode.parentMessage)
            messageInputViewModel.setActiveThread(mode.parentMessage)
        }
        MessageListViewModel.Mode.Normal -> {
            messageListHeaderViewModel.resetThread()
            messageInputViewModel.resetThread()
        }
    }
}

// Let the message input know when we are editing a message
messageListView.setMessageEditHandler { message ->
    messageInputViewModel.editMessage.postValue(message)
}

// Handle navigate up state
messageListViewModel.state.observe(this) { state ->
    if (state is MessageListViewModel.State.NavigateUp) {
        // Handle navigate up
    }
}

// Handle back button behaviour correctly when you're in a thread
val backHandler = {
    messageListViewModel.onEvent(MessageListViewModel.Event.BackButtonPressed)
}
messageListHeaderView.setBackButtonClickListener(backHandler)
// You should also consider overriding default Activity's back button behaviour
```
At that point you should be able to display the default chat view:
| Light Mode | Dark Mode |
| --- | --- |
|<img width="300" alt="Screenshot 2021-02-18 at 13 20 59" src="https://user-images.githubusercontent.com/17440581/108359070-ccadd980-71ef-11eb-9866-f6d19bb346bb.png">|<img width="300" alt="Screenshot 2021-02-18 at 13 19 49" src="https://user-images.githubusercontent.com/17440581/108359061-cb7cac80-71ef-11eb-8325-441fe9674900.png">|

From that point, you will be able to display and send messages, conduct different actions, as well as view different channel info.

### Handling Chat Actions
_MessageListView_ and _ChannelListView_ comes with a set of actions out of the box which is available by long-pressing a message. There are multiple available actions:
* Adding reaction
* Reply
* Thread reply
* Copy message
* Edit message (if you are an owner)
* Delete message (if you are an owner)
* Flag message (if it doesn't belong to you)
* Mute user who sends a message (if it doesn't belong to you)
* Block user who sends a message (if it doesn't belong to you)

| Light Mode | Dark Mode |
| --- | --- |
|<img width="300" alt="Screenshot 2021-02-18 at 13 21 15" src="https://user-images.githubusercontent.com/17440581/108359695-9c1a6f80-71f0-11eb-8850-533f81e23d55.png">|<img width="300" alt="Screenshot 2021-02-18 at 13 20 15" src="https://user-images.githubusercontent.com/17440581/108359693-9ae94280-71f0-11eb-9abc-bd22b13b620d.png">|

Most of the actions work out of the box but there is a possibility to change its behavior using different listeners and handlers:
```kotlin
messageListHeaderView.setTitleClickListener {
    // Handle title click
}
messageListView.setMessageClickListener { message ->
    // Handle message click
}
messageListView.setAttachmentClickListener { message, attachment ->
    // Handle attachment click
}
messageListView.setMessageEditHandler { message ->
    // Handle edit message
}
messageListView.setMessageDeleteHandler { message ->
    // Handle edit message
}
messageInputView.setOnSendButtonClickListener {
    // Handle send button click
}
```
The full lists of available listeners and handlers are available [here (MessageListHeaderView)](https://getstream.github.io/stream-chat-android/stream-chat-android-ui-components/stream-chat-android-ui-components/io.getstream.chat.android.ui.message.list.header/-message-list-header-view/index.html), [here (MessageListView)](https://getstream.github.io/stream-chat-android/stream-chat-android-ui-components/stream-chat-android-ui-components/io.getstream.chat.android.ui.message.list/-message-list-view/index.html), and [here (MessageInputView)](https://getstream.github.io/stream-chat-android/stream-chat-android-ui-components/stream-chat-android-ui-components/io.getstream.chat.android.ui.message.input/-message-input-view/index.html)

### Chat Customizations
Chat views can be configured either through code (mostly changing behavior) or attributes. Here you can find all available configurations:
* _MessageListHeaderView_ - [attributes](https://github.com/GetStream/stream-chat-android/blob/develop/stream-chat-android-ui-components/src/main/res/values/attrs_message_list_header_view.xml), [methods](https://getstream.github.io/stream-chat-android/stream-chat-android-ui-components/stream-chat-android-ui-components/io.getstream.chat.android.ui.message.list.header/-message-list-header-view/index.html)
* _MessageListView_ - [attributes](https://github.com/GetStream/stream-chat-android/blob/main/stream-chat-android-ui-components/src/main/res/values/attrs_message_list_view.xml), [methods](https://getstream.github.io/stream-chat-android/stream-chat-android-ui-components/stream-chat-android-ui-components/io.getstream.chat.android.ui.message.list/-message-list-view/index.html)
* _MessageInputView_ - [attributes](https://github.com/GetStream/stream-chat-android/blob/main/stream-chat-android-ui-components/src/main/res/values/attrs_message_input_view.xml), [methods](https://getstream.github.io/stream-chat-android/stream-chat-android-ui-components/stream-chat-android-ui-components/io.getstream.chat.android.ui.message.input/-message-input-view/index.html)

#### Changing Components
Let's slightly change the chat view by hiding the user avatar in the header and providing a custom empty state view.

| Light Mode | Dark Mode |
| --- | --- |
|<img width="300" alt="Screenshot 2021-02-18 at 14 22 49" src="https://user-images.githubusercontent.com/17440581/108363318-10571200-71f5-11eb-8c39-b593cd5c3fe8.png">|<img width="300" alt="Screenshot 2021-02-18 at 14 23 07" src="https://user-images.githubusercontent.com/17440581/108363322-11883f00-71f5-11eb-8600-8a18f73f63d7.png">|

We need to do following step to achieve that:
1. Modify _MessageListHeaderView_ layout:
```xml
    <io.getstream.chat.android.ui.message.list.header.MessageListHeaderView
        android:id="@+id/messagesHeaderView"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:streamUiMessageListHeaderShowUserAvatar="false"
        />
```

2. Set new empty state view to _MessageListView_:
```kotlin
val textView = TextView(context).apply {
    text = "There are no messages yet"
    setTextColor(Color.GREEN)
}
messageListView.setEmptyStateView(
    view = textView,
    layoutParams = FrameLayout.LayoutParams(
        FrameLayout.LayoutParams.WRAP_CONTENT,
        FrameLayout.LayoutParams.WRAP_CONTENT,
        Gravity.CENTER
     )
)
```

#### Changing Message Input View
_MessageInputView_ can be customized in two ways: Using XML and programmatically. 

##### Using XML
Many attributes from this view can be configured, like changing its color, the border and the color of the message input, fonts, components visibility... The whole list can be found [here](https://github.com/GetStream/stream-chat-android/blob/main/stream-chat-android-ui-components/src/main/res/values/attrs_message_input_view.xml).

One example of configuration:

```xml
<io.getstream.chat.android.ui.message.input.MessageInputView
    android:id="@+id/messageInputView"
    android:layout_width="0dp"
    android:layout_height="wrap_content"
    android:background="@color/grey_light"
    app:streamUiMessageInputEditTextBackgroundDrawable="@drawable/stream_ui_shape_edit_text_squared"
    app:streamUiMessageInputTextStyle="italic"
    app:streamUiMessageInputDividerBackgroundDrawable="@drawable/stream_ui_divider_green"
    app:streamUiMessageInputTextColor="@color/stream_ui_white"
    />
```

Will create this version of the MessageInputView:

![example1 1](https://user-images.githubusercontent.com/10619102/113179964-915aed80-9226-11eb-8060-c6179ee5d3f4.jpeg)

With a different configuration:
```xml
<io.getstream.chat.android.ui.message.input.MessageInputView
    android:id="@+id/messageInputView"
    android:layout_width="0dp"
    android:layout_height="wrap_content"
    app:layout_constraintBottom_toBottomOf="parent"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintTop_toBottomOf="@+id/messageListView"
    app:streamUiMessageInputEditTextBackgroundDrawable="@drawable/stream_ui_shape_edit_text_rounded"
    app:streamUiMessageInputTextStyle="italic"
    android:background="@color/stream_ui_black"
    app:streamUiMessageInputDividerBackgroundDrawable="@drawable/stream_ui_divider_green"
    app:streamUiMessageInputTextColor="@color/stream_ui_white"
    />
```

we get:

![example2 1](https://user-images.githubusercontent.com/10619102/113180284-f0b8fd80-9226-11eb-8e91-6b90adbe5075.jpeg)

And different configurations can be used to achieve the desired appearance of `MessageListView`. If you don't have the need to change this View appearance at runtime, XML should be enough. But if you need to able to customize it at runtime, then you can use `MessageInputViewStyle` as described in the next section. 

##### Configuring programmatically using `MessageInputViewStyle` 
Many views in this SDK can be configured by changing the configuration class inside [TransformStyle](https://github.com/GetStream/stream-chat-android/blob/develop/stream-chat-android-ui-components/src/main/kotlin/io/getstream/chat/android/ui/TransformStyle.kt). 

Just change the instance of `messageInputStyleTransformer`. Example: 

```kotlin
TransformStyle.messageInputStyleTransformer = StyleTransformer { viewStyle ->
    viewStyle.copy(
        messageInputTextColor = ContextCompat.getColor(requireContext(), R.color.stream_ui_white)
    )
}
```
NOTE: The transformer should be set before the view is rendered to make sure that the new style was applied.


#### Changing Messages Style Using XML
Let's change the style of messages sent by the current user.
| Light Mode | Dark Mode |
| --- | --- |
|<img width="300" alt="Screenshot 2021-02-18 at 14 28 42" src="https://user-images.githubusercontent.com/17440581/108363923-bf93e900-71f5-11eb-951b-0ab57ef20aad.png">|<img width="300" alt="Screenshot 2021-02-18 at 14 28 21" src="https://user-images.githubusercontent.com/17440581/108363915-be62bc00-71f5-11eb-8fe8-8701d40dadc5.png">|

In order to do that, we need to add additional attributes to _MessageListView_:
```xml
    <io.getstream.chat.android.ui.message.list.MessageListView
        android:id="@+id/messageListView"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:layout_marginHorizontal="0dp"
        android:clipToPadding="false"
        app:layout_constraintBottom_toTopOf="@+id/messageInputView"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/messagesHeaderView"
        app:streamUiMessageBackgroundColorMine="#70AF74"
        app:streamUiMessageBackgroundColorTheirs="#FFFFFF"
        app:streamUiMessageTextColorMine="#FFFFFF"
        app:streamUiMessageTextColorTheirs="#000000"
        />
```

#### Changing Messages Style Programmatically
Both _MessageListView_ and its view holders can be configured programmatically (a list of supported customizations can be found [here](https://getstream.github.io/stream-chat-android/stream-chat-android-ui-components/stream-chat-android-ui-components/io.getstream.chat.android.ui.message.list/-message-list-view-style/index.html) and [here](https://getstream.github.io/stream-chat-android/stream-chat-android-ui-components/stream-chat-android-ui-components/io.getstream.chat.android.ui.message.list/-message-list-item-style/index.html)):
Let's make an example and try to modify the default view which allows scrolling to the bottom when the new message arrives:
| Before | After |
| --- | --- |
|<img width="325" alt="Screenshot 2021-04-12 at 11 53 58" src="https://user-images.githubusercontent.com/17440581/114376835-4aee8280-9b86-11eb-827d-f0db60b150e7.png">|<img width="325" alt="Screenshot 2021-04-12 at 11 56 15" src="https://user-images.githubusercontent.com/17440581/114376840-4c1faf80-9b86-11eb-9dfe-1cea7af8af6b.png">|

In order to achieve such effect we need to provide custom _TransformStyle.messageListStyleTransformer_:
```kotlin
TransformStyle.messageListStyleTransformer = StyleTransformer { defaultViewStyle ->
    defaultViewStyle.copy(
        scrollButtonViewStyle = defaultViewStyle.scrollButtonViewStyle.copy(
            scrollButtonColor = Color.RED,
            scrollButtonUnreadEnabled = false,
            scrollButtonIcon = ContextCompat.getDrawable(requireContext(), R.drawable.stream_ui_ic_clock)!!,
        ),
    )
}
```

Let's make another example and apply the green style from the previous paragraph, but this time programmatically:
| Before | After |
| --- | --- |
|<img width="325" alt="Screenshot 2021-04-12 at 12 03 07" src="https://user-images.githubusercontent.com/17440581/114378044-99505100-9b87-11eb-960d-a9134d0959a2.png">|<img width="325" alt="Screenshot 2021-04-12 at 12 06 24" src="https://user-images.githubusercontent.com/17440581/114378048-99e8e780-9b87-11eb-855b-c4b17049a3bf.png">|

We are going to use custom _TransformStyle.messageListItemStyleTransformer_:
```kotlin
TransformStyle.messageListItemStyleTransformer = StyleTransformer { defaultViewStyle ->
    defaultViewStyle.copy(
        messageBackgroundColorMine = Color.parseColor("#70AF74"),
        messageBackgroundColorTheirs = Color.WHITE,
        textStyleMine = defaultViewStyle.textStyleMine.copy(color = Color.WHITE),
        textStyleTheirs = defaultViewStyle.textStyleTheirs.copy(color = Color.BLACK),
    )
}
```

NOTE: The transformers should be set before the views are rendered to make sure that the new style was applied.

### Creating Custom Message List View Holder Factory
_MessageListView_ provides a mechanism for completely changing the default view holders, as well as introducing different types of views. All you need to do is to provide your own _MessageListItemViewHolderFactory_. Let's say that we want to move all message bubbles to the right, make their background green, and add a signature below every message.
| Light Mode | Dark Mode |
| --- | --- |
|<img width="300" alt="Screenshot 2021-02-18 at 15 02 30" src="https://user-images.githubusercontent.com/17440581/108368458-c2dda380-71fa-11eb-8901-efeb71b7de25.png">|<img width="300" alt="Screenshot 2021-02-18 at 15 02 42" src="https://user-images.githubusercontent.com/17440581/108368461-c40ed080-71fa-11eb-820f-339662d2879a.png">|

We are going to use _View Binding_ and _CardView_ from Material Components to simplify things:
NOTE: We are going to override only one type of view _Plain Text_. Other types can be overridden in a similar way:
1. Create _custom_plain_text_item.xml_ layout:
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginHorizontal="8dp"
    android:layout_marginVertical="4dp"
    >

    <androidx.cardview.widget.CardView
        android:id="@+id/messageTextContainer"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:cardBackgroundColor="#70AF74"
        app:cardCornerRadius="8dp"
        app:cardElevation="2dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        >

        <TextView
            android:id="@+id/messageTextView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="8dp"
            android:textColor="#000000"
            android:textSize="16sp"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            />

    </androidx.cardview.widget.CardView>

    <TextView
        android:id="@+id/signatureTextView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="4dp"
        android:textColor="#CCCCCC"
        android:textSize="12sp"
        app:layout_constraintEnd_toEndOf="@id/messageTextContainer"
        app:layout_constraintTop_toBottomOf="@id/messageTextContainer"
        />
</androidx.constraintlayout.widget.ConstraintLayout>
```
2. Create custom view holder and view holder factory
```kotlin
class CustomMessageListItemViewHolderFactory : MessageListItemViewHolderFactory() {
    override fun createViewHolder(
        parentView: ViewGroup,
        viewType: Int,
    ): BaseMessageItemViewHolder<out MessageListItem> {
        return if (viewType == MessageListItemViewType.PLAIN_TEXT) {
            CustomMessagePlainTextViewHolder(parentView, listenerContainer)
        } else {
            super.createViewHolder(parentView, viewType)
        }
    }
}

class CustomMessagePlainTextViewHolder(
    parent: ViewGroup,
    listeners: MessageListListenerContainer,
    val binding: CustomPlainTextItemBinding =
        CustomPlainTextItemBinding.inflate(
            LayoutInflater.from(parent.context),
            parent,
            false
        ),
) : BaseMessageItemViewHolder<MessageListItem.MessageItem>(binding.root) {

    init {
        // Handle clicks
        binding.root.setOnClickListener {
            listeners.messageClickListener.onMessageClick(data.message)
        }
        binding.root.setOnLongClickListener {
            listeners.messageLongClickListener.onMessageLongClick(data.message)
            true
        }
    }

    override fun bindData(data: MessageListItem.MessageItem, diff: MessageListItemPayloadDiff?) {
        binding.messageTextView.text = data.message.text
        binding.signatureTextView.text = "Sent by ${data.message.user.name}"
    }
}
```
3. Set custom view holder factory
```kotlin
messageListView.setMessageViewHolderFactory(CustomMessageListItemViewHolderFactory())
```

## Suggestion List View
_SuggestionListView_ is a view which cooperates with _MessageInputView_ and displays available commands and mentions.
| Light Mode | Dark Mode |
| --- | --- |
|<img width="300" alt="Screenshot 2021-02-18 at 15 37 39" src="https://user-images.githubusercontent.com/17440581/108372657-544f1480-71ff-11eb-8027-cb191aa1a987.png">|<img width="300" alt="Screenshot 2021-02-18 at 15 36 26" src="https://user-images.githubusercontent.com/17440581/108372649-531de780-71ff-11eb-9a65-c3348659f90d.png">|
|<img width="300" alt="Screenshot 2021-02-18 at 15 38 01" src="https://user-images.githubusercontent.com/17440581/108372659-544f1480-71ff-11eb-8c6e-aa152855b656.png">|<img width="300" alt="Screenshot 2021-02-18 at 15 37 14" src="https://user-images.githubusercontent.com/17440581/108372652-53b67e00-71ff-11eb-9657-06946a7c33d1.png">|

### Connecting Suggestion List View With Message Input View
_SuggestionListView_ needs to be added to the layout together with _MessageInputView_. Here's an example for [Chat Layout](#creating-chat-layout):
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    >

    <io.getstream.chat.android.ui.message.list.header.MessageListHeaderView
        android:id="@+id/messagesHeaderView"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        />

    <io.getstream.chat.android.ui.message.list.MessageListView
        android:id="@+id/messageListView"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:layout_marginHorizontal="0dp"
        android:clipToPadding="false"
        app:layout_constraintBottom_toTopOf="@+id/messageInputView"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/messagesHeaderView"
        />

    <io.getstream.chat.android.ui.suggestion.list.SuggestionListView
        android:id="@+id/suggestionListView"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toTopOf="@id/messageInputView"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        />

    <io.getstream.chat.android.ui.message.input.MessageInputView
        android:id="@+id/messageInputView"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/messageListView"
        />

</androidx.constraintlayout.widget.ConstraintLayout>
```
Besides that, you need to pass _SuggestionListView_ to _MessageInputView_:
```kotlin
messageInputView.setSuggestionListView(suggestionListView)
```

From that point, you will be able to see either available commands (by clicking on _light button_ or typing **/**), and available mentions (by typing **@**).

## Mention List View
_MentionListView_ is a view that is responsible for showing previews of messages which contains current user mention.
| Light Mode | Dark Mode |
| --- | --- |
|<img width="300" alt="Screenshot 2021-02-19 at 10 41 34" src="https://user-images.githubusercontent.com/17440581/108487097-26b9a800-729f-11eb-9575-484c6f651102.png">|<img width="300" alt="Screenshot 2021-02-19 at 10 41 13" src="https://user-images.githubusercontent.com/17440581/108487094-25887b00-729f-11eb-9726-348ee1342242.png">|

### Adding Mention List View And Binding With View Model
Here's an example layout containing _MentionListView_:
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    >

    <io.getstream.chat.android.ui.mention.list.MentionListView
        android:id="@+id/mentionsListView"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        />

</androidx.constraintlayout.widget.ConstraintLayout>
```
Just like other views - _MentionListView_ comes together with a view model which is responsible for providing necessary data:
```kotlin
// Create view model
val viewModel: MentionListViewModel by viewModels()
// Bind with view
viewModel.bindView(mentionListView, viewLifecycleOwner)
```
From that point, you should be able to see messages which contain current user mention.

### Handling Mention List View Actions
_MentionListView_ allows to configure common actions (e.g. click on a single item):
```kotlin
mentionListView.setMentionSelectedListener { message ->
    // Handle mention click
}
```
The full list of available listeners is available [here](https://getstream.github.io/stream-chat-android/stream-chat-android-ui-components/stream-chat-android-ui-components/io.getstream.chat.android.ui.mention.list/-mention-list-view/index.html).


## Search View
The SDK provides two views: _SearchInputView_ and _SearchResultListView_ which can be used to search and display messages that contain specific text in all channels in which the current user is a member.

### Creating Search View Layout
Here you can find an example layout:
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#FCFCFC"
    >

    <io.getstream.chat.android.ui.search.SearchInputView
        android:id="@+id/searchInputView"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_margin="8dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        />

    <io.getstream.chat.android.ui.search.list.SearchResultListView
        android:id="@+id/searchResultListView"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/searchInputView"
        />

</androidx.constraintlayout.widget.ConstraintLayout>

```
### Binding Search View Components
In order to display search results, you need to bind _SearchResultListView_ with the view model and pass search query from _SearchInputView_ to the same view model:
```kotlin
// Get view model
val searchViewModel: SearchViewModel by viewModels()

// Pass query to view model
searchInputView.apply {
    setSearchStartedListener { query ->
        // Pass query when search was preformed
        searchViewModel.setQuery(query)
    }
    setDebouncedInputChangedListener { query ->
        // You can also track debounced search input changes
    }
    setContinuousInputChangedListener { query ->
        // You can also track continuous search input changes
    }
}

// Bind search result list view with view model
searchViewModel.bindView(searchResultView, viewLifecycleOwner)

// You can also handle search result clicks 
searchResultView.setSearchResultSelectedListener { message ->
    // Handle search result click
}
```
From that point, you should be able to conduct messages search and see result similarly to:
| Light Mode | Dark Mode |
| --- | --- |
|<img width="300" alt="Screenshot 2021-02-19 at 10 57 38" src="https://user-images.githubusercontent.com/17440581/108495136-b3b52f00-72a8-11eb-8771-a11e08352587.png">|<img width="300" alt="Screenshot 2021-02-19 at 10 58 04" src="https://user-images.githubusercontent.com/17440581/108495142-b4e65c00-72a8-11eb-8859-6a866508dbcb.png">|

## Attachment Gallery
_AttachmentGalleryActivity_ is an _Activity_ used to display attachments that the users have sent in the chat. It is an image gallery where users can see the pictures, share, download, and use a menu to navigate through the pictures.
| Light Mode | Dark Mode |
| --- | --- |
|<img width="300" alt="Screenshot 2021-02-19 at 12 05 50" src="https://user-images.githubusercontent.com/17440581/108498641-73a47b00-72ad-11eb-8f77-ea46db699efa.png">|<img width="300" alt="Screenshot 2021-02-19 at 12 05 06" src="https://user-images.githubusercontent.com/17440581/108498634-70a98a80-72ad-11eb-822d-9e8ab6043a48.png">|
|<img width="300" alt="Screenshot 2021-02-19 at 12 06 03" src="https://user-images.githubusercontent.com/17440581/108498642-743d1180-72ad-11eb-8882-8d25c5621141.png">|<img width="300" alt="Screenshot 2021-02-19 at 12 05 21" src="https://user-images.githubusercontent.com/17440581/108498640-72734e00-72ad-11eb-9eaa-8586cab9652c.png">|



### Navigating To Attachment Gallery
By default, the Attachment Gallery is opened when a user clicks on an attachment in _MessageListView_. In that case, all actions mentioned above have a default implementation, which can be changed by overriding _MessageListView_'s handlers.
You can also navigate to _AttachmentGalleryActivity_ but in that case, you will need to implement all available actions:
```kotlin
// Create Attachment Gallery Destination
val destination = AttachmentGalleryDestination(
    requireContext(),
    attachmentReplyOptionHandler = { resultItem ->
        // Handle reply
    },
    attachmentShowInChatOptionHandler = { resultItem ->
        // Handle show image in chat
    },
    attachmentDownloadOptionHandler = { resultItem ->
        // Handle download image
    },
    attachmentDeleteOptionClickHandler = { resultItem ->
        // Handle delete image
    },
)

// Register destination with the ActivityResultRegistry
activity?.activityResultRegistry?.let { registry ->
    destination.register(registry)
}

// Set the data to display
destination.setData(attachmentGalleryItems = listOf(), attachmentIndex = 0)

// Fire the navigation request
ChatUI.instance().navigator.navigate(destination)
```

## Global Customization

The SDK provides two entry points for global customization: 
- The [ChatUI](https://github.com/GetStream/stream-chat-android/blob/develop/stream-chat-android-ui-components/src/main/kotlin/io/getstream/chat/android/ui/ChatUI.kt) class to override such things as fonts, url signing logic, etc.
- The [TransformStyle](https://github.com/GetStream/stream-chat-android/blob/develop/stream-chat-android-ui-components/src/main/kotlin/io/getstream/chat/android/ui/TransformStyle.kt) class to override view attributes programmatically.

### Global View Style Customization

If you want to customize view styles programmatically you can override corresponding `StyleTransformer` in the `TransformStyle` class: 

```kotlin
TransformStyle.avatarStyleTransformer = StyleTransformer { avatarStyle ->
    avatarStyle.copy(
        onlineIndicatorColor = Color.BLUE,
        // more overrides here
    )
}
TransformStyle.channelListStyleTransformer = StyleTransformer { channelListViewStyle ->
    channelListViewStyle.copy(
        optionsEnabled = false,
        // more overrides here
    )
}
TransformStyle.messageListStyleTransformer = StyleTransformer { messageListViewStyle ->
    messageListViewStyle.copy(
        backgroundColor = Color.BLUE,
        // more overrides here
    )
}
TransformStyle.messageListItemStyleTransformer = StyleTransformer { messageListItemStyle ->
    messageListItemStyle.copy(
        messageBackgroundColorMine = Color.BLUE,
        // more overrides here
    )
}
TransformStyle.messageInputStyleTransformer = StyleTransformer { messageInputViewStyle ->
    messageInputViewStyle.copy(
        backgroundColor = Color.BLUE,
        // more overrides here
    )
}
TransformStyle.scrollButtonStyleTransformer = StyleTransformer { scrollButtonViewStyle ->
    scrollButtonViewStyle.copy(
        scrollButtonColor = Color.BLUE,
        // more overrides here
    )
}
TransformStyle.viewReactionsStyleTransformer = StyleTransformer { viewReactionsViewStyle ->
    viewReactionsViewStyle.copy(
        bubbleColorMine = Color.BLUE,
        // more overrides here
    )
}
TransformStyle.editReactionsStyleTransformer = StyleTransformer { editReactionsViewStyle ->
    editReactionsViewStyle.copy(
        bubbleColorMine = Color.BLUE,
        // more overrides here
    )
}
```
