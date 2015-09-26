0. Make sure you are [discoverable](https://github.com/remap/ndncon/wiki/How-to-use#discovery-setup)
1. Open _ndncon_ Preferences (click setting button on the main _ndncon_ window, the one with gear icon, or press hotkey `⌘+,`)
2. Preferences window should appear:

    ![preferences window](https://www.dropbox.com/s/8dmnavvbtb5h1sq/Screen%20Shot%202014-10-09%20at%205.26.42%20PM.png?dl=1)

3. Provide your username and publishing prefix in "General" tab.

    > **NOTE: Publishing prefix should be the same as your home hub's prefix. I.e. if you connect to REMAP hub, your publishing prefix should be _/ndn/edu/ucla/remap_. If these prefixes do not match, other users will not be able to fetch your streams.**

4. Choose "Advanced" tab on Preferences window and select "Media streams":

    ![media streams](https://www.dropbox.com/s/79g19w4p6k1dvpz/Screen%20Shot%202015-09-16%20at%204.59.42%20PM.png?dl=1)

5. Add audio, video or screen sharing stream configuration by clicking on corresponding button. 
  - This stream configuration will be used each time you want to start publishing. 
  - You can configure each media stream by adding more media threads with different encoding quality or resolutions.
    
    > This window allows you to configure your default publishing configuration according to the NDN-RTC namespace where each publisher can have several cameras/microphones connected and publish in several different encoding rates simultaneously

6. Reveal main _ndncon_ window:

    ![roster](https://www.dropbox.com/s/dalgbs094l9mrww/roster_main.png?dl=1)
    
    Next to your username you can find four buttons:
    - Settings
    - Audio filter
    - Video filter
    - Publish button
    
    Audio and Video filters allow you to quickly enable or disable streams from your configuration (defined at step 5). Filters are also active during publishing.

    > NOTE: Publish button is disabled when all filters are turned off.

7. Click on "Publish" button (it should turn glowing green). "streams" window should appear with your currently published streams in the upper section:

    ![publishing](https://www.dropbox.com/s/lsjwwa2z4ft5a55/publishing.png?dl=1)