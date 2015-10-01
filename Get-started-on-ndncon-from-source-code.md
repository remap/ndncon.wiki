To run _ndncon_ on your Mac, you need to install ndn-cxx, NFD and other prerequisites first. There are two ways to install these software: building from source and installing from binaries. The followings are brief steps and detailed information is here: [Getting started with ndn-cxx](http://named-data.net/doc/ndn-cxx/current/INSTALL.html), [Getting Started with NFD](http://named-data.net/doc/NFD/current/INSTALL.html) and [NFD FAQ](http://named-data.net/doc/NFD/current/FAQ.html). Read the rest of [this wiki](https://github.com/remap/ndncon/wiki) for advanced usage.

This wiki page focus on starting _ndncon_ by building source code. If you want to install binaries directly, please click [here](https://https://github.com/remap/ndncon/wiki/Get-started-on-ndncon-quickly).

# Get started by building from source code on MacOS X

## Install NFD

(If you don't already have it another way.)

0. Open Mac App Store, search Xcode and install it. After installation, open Xcode and agree its terms and conditions.

1. Install MacPorts and pkgconfig:

    If you are not using MacPorts yet, go to the [MacPorts website](https://www.macports.org/install.php) and install the MacPorts package.

    After installation of MacPorts, use this command to install pkgconfig:
    ```
sudo port install pkgconfig boost sqlite3 libcryptopp
    ```

2. Open terminal on Mac, and download ndn-cxx and NFD source code from Github:

    ```
## Download ndn-cxx
git clone https://github.com/named-data/ndn-cxx
## Download NFD
git clone --recursive https://github.com/named-data/NFD
    ```

3. To install ndn-cxx, change directory to the ndn-cxx root. Enter:

    ```
cd _path/to/ndn-cxx_
./waf configure --with-examples
./waf
sudo ./waf install
    ```

4. To install NFD, change directory to the NFD root. Enter:

    ```
cd _path/to/nfd_
./waf configure
./waf
sudo ./waf install
sudo cp /usr/local/etc/ndn/nfd.conf.sample /usr/local/etc/ndn/nfd.conf
    ```

## Register a route

(If this is not done in another way in your own configuration.)

5. Start NFD and connect to NDN testbed hub:

    ```
nfd-start
    ```

    Then your Mac will ask your permission to unlock Keychain for NFD, choose "always allow".

    Connect to your home hub: find a hub geographically nearby to you on [NDN testbed](http://ndnmap.arl.wustl.edu/), zoom in and click the hub node icon on the map.

    From the hub NFD status webpage, copy the url or ip address from your browser url bar. For example, click REMAP hub, copy the url, and get url like "_http://aleph.ndn.ucla.edu/_". Remove "http", "/" and ":" and get a string like "_aleph.ndn.ucla.edu_", and then enter:
     ```
nfdc register / udp://_hubaddress_(e.g._aleph.ndn.ucla.edu_)
    ```

    This should output something like this:
    ```
Successful in name registration: ControlParameters(Name: /ndn, FaceId: 260, Origin: 255, Cost: 0, Flags: 1, )
    ```

## Download _ndncon_ and Configure it:

6. Download _ndncon_:

    _ndncon_ download link: https://github.com/remap/ndncon/releases

7. Configure _ndncon_:

    Double click _ndncon_ app to open it. Then your Mac will ask your permission to unlock Keychain for _ndncon_, choose "always allow".

    Open _ndncon_ Preferences window (click setting button, the one with a gear icon, or hotkey “⌘+,”)
Setting up prefix and _ndncon_ username:

    ![_ndncon_ setting button](https://raw.githubusercontent.com/jiachenwang/ndncon/readme-screenshots/screenshots/ndncon%20Setting%20Icon.png)

    ![_ndncon_ Preferences window](https://raw.githubusercontent.com/jiachenwang/ndncon/readme-screenshots/screenshots/ndnconPreferenceswindow.png)

    Setting up prefix and _ndncon_ username:

    Open “General” tab:

   Fill in a username (avoid using slashes - this will be your _ndncon_ username, the one that other people will see in “Active users” window)

    Fill in your NDN home hub prefix. For example, if you connect to REMAP hub, the prefix should be /ndn/edu/ucla/remap (make sure that this prefix corresponds to your home hub’s prefix, otherwise you won’t be discoverable for other _ndncon_ users) You can find all NDN testbed hub prefix [here](http://www.arl.wustl.edu/~jdd/ndnstatus/ndn_prefix/tbs_ndnx.html).

## Fetch a stream 

8. Fetch media stream from active user, please see [here](https://github.com/remap/ndncon/wiki/How-to-fetch-media-stream-from-active-user). Some demo streams like "remap" and "freeculture" are always available and should appear when you start it first - try these. 