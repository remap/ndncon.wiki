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