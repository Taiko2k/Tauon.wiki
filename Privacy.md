User privacy has been a major design consideration in the development of Tauon Music Box.

A design direction has been to not include any telemetry or update checking. Standard use of the application should not produce any network activity unless implicitly required such as in the following actions:

 - Enabling the 'artist info' panel sends the currently playing artist name to Last.fm
 - Enabling last.fm and/or ListenBrainz sends metadata of the currently playing track to respective websites.
 - Selecting 'fetch lyrics' sends track metadata to LyricWiki
 - Activating 'Start Broadcast' listens and accepts network connections to stream audio
 - Activating web server listens and accepts network connections to serve metadata and image files from imported folders. Allows limited playback control and serves playlist information.