# Defining a Zone

OUTDATED, TODO Re-write.

The Access Control hardware forms a mesh network, but there are practical limitations on how large a mesh can be;
* Devices cannot connect to more than 4 branches
* The more downstream devices there are, the longer a device spends relaying messages (therefore having less time for internal tasks)
* Devices far from the center have a higher chance of dropping off as the mesh rebuilds itself/heals, and will take longer to re-attach.

Therefore, it is recommended to group Access Control into "zones". Each zone should contain;
* 1 Gateway
* No more than 20-40 Access Control devices

A zone should also be a generally condensed, round-like space;
* Gateway near the center
* No major obstacles (ceilings, metal walls, etc.) between large parts of the network
* Minimize the distance between the furthest node and the Gateway

Good zone examples:
* A room with machines in it, and the adjoining room (separated by drywall)
* A mostly-open floor of a building
* A classroom with lots of machines in it

A zone is defined by having a unique SSID and channel assigned to every device in that zone. Zones near each other should not have the same SSID, as it may cause issues with devices attempting to link together. Zones running on the same channel may interfere with each other. 

