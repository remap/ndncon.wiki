# Configure
## Basic settings
- Start NdnCon app
- Select menu "NdnCon" -> "Preferences..." (or press Cmd+,)
- Preferences window should appear:

![preferences window](https://www.dropbox.com/s/8dmnavvbtb5h1sq/Screen%20Shot%202014-10-09%20at%205.26.42%20PM.png?dl=1)

- Provide your username and publishing prefix (usually, publishing prefix should correspond to your certificate issued by [ndncert](http://ndncert.named-data.net))

>NOTE: every time you change any of settings on this tab, NdnCon will try to establish connection with NDN daemon using these settings and register your NDN-RTC publishing prefix if it's last attempt of doing this was successful. If NdnCon experience any kind of error during this operation, it'll notify user with the following alert:
![connection error alert](https://www.dropbox.com/s/wzl6o7s6y3hpe9c/Screen%20Shot%202014-10-09%20at%205.42.16%20PM%201.png?dl=1)

## Publishing settings
- Choose "Advanced" tab on Preferences window
- Advanced view allows you to configure such settings as logging level, forward error correction enabled by default and others:
![advanced settings](https://www.dropbox.com/s/rlke9pgxitfuakl/Screen%20Shot%202014-10-09%20at%205.44.41%20PM.png?dl=1)
- Choose "Media streams" and make sure that your configuration satisfies your needs (you can add/remove audio/video streams and encoding threads):
![media streams](https://www.dropbox.com/s/196n7abhe5ycwro/Screen%20Shot%202014-10-09%20at%205.44.54%20PM.png?dl=1)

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

# NDN daemon configuration

No specific configuration for NDN daemon is required. However, in order to fetch from other users on the testbed, your local daemon should be connected to some testbed hub (usually, this should be the hub, associated with your institution):

* register your prefix and make sure hub created a back route to your local daemon by using ndnping:

`$ nfdc register /ndn/edu/ucla/remap udp://128.97.98.7 && ndnping /ndn/edu/ucla/remap`

* forward any interests starting with "/ndn" to your testbed hub:

`$ nfdc register /ndn udp://128.97.98.7`