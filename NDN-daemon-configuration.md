No specific configuration for NDN daemon is required. However, in order to fetch from other users on the testbed, your local daemon should be connected to some testbed hub (usually, this should be the hub, associated with your institution):

* register your prefix and make sure hub created a back route to your local daemon by using ndnping:

`$ nfdc register /ndn/edu/ucla/remap udp://128.97.98.7 && ndnping /ndn/edu/ucla/remap`

* forward any interests starting with "/ndn" to your testbed hub:

`$ nfdc register /ndn udp://128.97.98.7`