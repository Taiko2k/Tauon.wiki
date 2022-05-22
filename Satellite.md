> :information_source: Added in v7.2.2

Tauon can be used as a network source itself! This function lets you import playlists from another running instance of Tauon Music Box on the same network.

Limitations:
 - Only to be used on the same local LAN.
 - Is read-only, so you can't manage your collection remotely, remote changes won't be saved.

How to set up:
 1. On the ***source*** instance, go to MENU > Settings > Function > pg4 > and check **Enable remote control**.
    > :warning: This protocol is unauthenticated and unsecured. Only use over a trusted network and do not expose PC directly to the internet.
 2. Take note of the IP of the source computer. The command `ip a` can help.
 3. On the ***satellite*** instance, go MENU > Settings > Accounts > Satellite. Type in the IP (just the IP, no protocol or port).
 4. Type the name of a playlist that is on the source and click **Get playlist**. The playlist should then be imported.