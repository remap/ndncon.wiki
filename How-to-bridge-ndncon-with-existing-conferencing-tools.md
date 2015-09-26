One of our practices during community adoption of _ndncon_ is setting up bridges between conventional conference tools and _ndncon_. In order to achieve that, one will require third-party software like Soundflower which creates virtual audio devices on a host machine. 

Here are the steps for bridging _ndncon_ and Skype:

0. Prepare bridging machine to be [_ndncon_-ready](https://github.com/remap/ndncon/wiki/How-to-use).
1. Download and install [Soundflower](https://rogueamoeba.com/freebies/soundflower/) on bridging machine.
    Upon installation you can find two virtual audio devices in your System Preferences.
2. Set one virtual device as your system default input and the other one as your system default output. **Remember your choice! You'll need it in the next step**.
3. In Skype preferences, set your Microphone to be a whatever device you chose in step 3 for system's default output and Speakers to be the other device you've selected to be system's default input:

    ![](https://www.dropbox.com/s/rkgt4d0hmwbf04u/skype.png?dl=1)
    ![system pref input](https://www.dropbox.com/s/k0pvy4uoirgni8c/sp-i.png?dl=1)
    ![system pref output](https://www.dropbox.com/s/46onfpsq74x5283/sp-o.png?dl=1)

4. Open _ndncon_
5. [Publish](https://github.com/remap/ndncon/wiki/How-to-publish-media-stream) your audio stream. Publish your screen as the only video stream, if you need to.
6. [Organize a conference](https://github.com/remap/ndncon/wiki/How-to-organize-a-multi-party-conference) with enabled auto-fetch option: this way anyone who will join your conference on _ndncon_ will be automatically fetched by bridging machine and their audio streams will be played out into Skype's microphone. Conversely, Skype's audio output will be fed into _ndncon_'s input and published for your _ndncon_-followers.
