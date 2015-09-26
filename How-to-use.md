# Overview
There are few distinct atomic tasks a user may want to perform using _ndncon_:
- Fetch arbitrary media stream from other active user 
- Publish own media stream
- Join existing group text chat
- Start new group text chat

One may combine these atomic tasks in order to establish multiple streams fetching/publishing or bi-directional multi-party conference call.

The remainder of this manual will focus on helping to accomplish these atomic tasks:
- [How to publish media stream](#how-to-publish-media-stream)
- [How to fetch media stream from active user](#how-to-fetch-media-stream-from-active-user)
- [How to join group chat](#how-to-join-group-chat)
- [How to start new group chat](#how-to-start-new-group-chat)

You may as well be interested in advanced common practices like the following:
- [How to setup bridging with existing conference call services]()
- [How to organize a multi-party conference]()

But before diving into more details, please make sure your system satisfies [Requirements](#requirements) and [you are discoverable](#discovery-setup) on NDN network.

# Requirements
- MacOS X 10.9 or later;
- NFD or ndnd-tlv forwarder (installed)[http://named-data.net/doc/NFD/current/INSTALL.html] and (configured)[http://named-data.net/doc/NFD/current/FAQ.html#how-to-configure-nfd-security] properly.

# Discovery Setup
Automatic user discovery supported by _ndncon_ helps discover new active users on your NDN network. This is crucial if you'd like to have stream followers (those who will fetch your media streams).

If you want to be discoverable on your NDN network, you have to ensure several things:

* NFD is running on your local machine:
<pre>
$ nfd-start
</pre>

* connect to your home hub (NDN hub on the network you've chosen to connect to)
<pre>
$ nfdc register / udp://&lt;your_home_hub_name_or_ip_address&gt;
</pre>

* make sure that your home hub has registered **two prefixes** towards your machine:
  * broadcast prefix (should be `/ndn/broadcast`)
  * hub's home prefix (for [existing NDN testbed](http://ndnmap.arl.wustl.edu), you can find these prefixes [here](http://www.arl.wustl.edu/~jdd/ndnstatus/ndn_prefix/tbs_ndnx.html))

> **NOTE: [Existing NDN testbed](http://ndnmap.arl.wustl.edu) manages registration of aforementioned prefixes automatically. I.e. once you registered prefix from your machine to an NDN testbed hub, this hub automatically will register broadcast prefix and its' corresponding home prefix towards your machine.**

_Two-way prefix registration ensures that other users will see your published information as well as you will be able to fetch theirs._

## How to publish media stream

## How to fetch media stream

## How to join group chat

## How to start new group chat

## Basic settings
- Start NdnCon app
- Select menu "NdnCon" -> "Preferences..." (or press Cmd+,)
- Preferences window should appear:

![preferences window](https://www.dropbox.com/s/8dmnavvbtb5h1sq/Screen%20Shot%202014-10-09%20at%205.26.42%20PM.png?dl=1)

- Provide your username and publishing prefix in "General" tab (usually, publishing prefix should correspond to your certificate issued by [ndncert](http://ndncert.named-data.net))

## Publishing settings
- Choose "Advanced" tab on Preferences window
- Advanced view allows you to configure such settings as logging level, forward error correction and others:
![advanced settings](https://www.dropbox.com/s/9ldcgo3fo68g2uq/Screen%20Shot%202015-09-16%20at%205.02.59%20PM.png?dl=1)
- Choose "Media streams" and make sure that your configuration satisfies your needs (you can add/remove audio/video streams and encoding threads):
![media streams](https://www.dropbox.com/s/79g19w4p6k1dvpz/Screen%20Shot%202015-09-16%20at%204.59.42%20PM.png?dl=1)

> This view allows you to configure your default publishing configuration according to the [NDN-RTC namespace]() where each publisher can have several cameras/microphones connected which and publish in several different encoding rates simultaneously:

> ![publisher](https://www.dropbox.com/s/xkskljdepw612zd/publisher_many_streams.png?dl=1)

# Main window

![main windo](https://www.dropbox.com/s/bed41h1wqbsf2d3/Screen%20Shot%202014-10-08%20at%2010.55.09%20PM.png?dl=1)

* Main window is separated into several areas:
  * User list
    * Allows you to manage local user list by adding/removing users 
    * To add new user, press "+" at the bottom of user list or press Ctrl+N
    * To remove existing user, select it and press "-" button or press Delete key
    * To alter existing user, double click on his name or prefix:
      ![user alter]
  * Conversation status view
    * Displays current conversation status: 
      * offline (gray color)
      * online, not publishing (blue color)
      * online, publishing (green color)
    * Displays usernames of all the participants in conversation
  * Status panel
    * Displays your current status
      * offline (gray color)
      * online, not publishing (blue color)
      * online, publishing (green color)
    * Allows changing statuses
  * User view (if user is selected)
     * Shows remote user's publishing configuration and allows to fetch her streams:

![user view](https://www.dropbox.com/s/kwomrakqn5qss2i/Screen%20Shot%202014-10-08%20at%2010.55.47%20PM.png?dl=1)
  * Conversation view:
    * Conversation view has several areas:
      * Local streams - displays previews for your currently published streams
      * Remote streams - displays previews for currently fetched streams (note, that it's an actual video stream, not a static image)
      * Selected streams - renders currently selected stream and some additional information:
        * Left-top corner: username and stream name with full media thread prefix
        * Right-top corner: currently fetched media thread and fetching status
        * Right-bottom corner: fetching events (like skipped frames, rebufferings, etc.)
        * Bottom panel: "End conversation" button and "Statistics"

![conversation view](https://www.dropbox.com/s/x3b2vboo366yqtv/conversation_view.png?dl=1)
![statistics](https://www.dropbox.com/s/ufi9y8hkppfx8iv/stat.png?dl=1)

> In order to stop publishing or fetching particular stream, press "X" in the right top corner of the preview