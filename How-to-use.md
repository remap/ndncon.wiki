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

# NDN daemon configuration

# Publish

# Fetch