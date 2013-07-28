## Coming features

- SSH Port forwarding
- Editing recordings
- Fixing AutoRec editing (missing some fields there)
- Visual EPG

## 'XYZ' video player does not show up on the player list

Every player that supports starting a stream via URL is supported. For that you just need to find what is the URL that's registered in iOS for that program and fill "Custom Player Prefix" in Settings menu. 

As an example, VLC uses the prefix vlc://url , so you would add "vlc" to the Custom Player Prefix. 

If you find a player that you want added to the list, you can [add an issue](https://github.com/zipleen/tvheadend-iphone-client/issues) specifying the player name and prefix. If you don't know the prefix, you need to find it first before submitting the issue and test it with "Custom Player Prefix". 

## What is Custom Player URL

See the question above this one.

## What is Auto Start Polling / Why is the spinning network icon always active ?

In short, keep this option enabled. If you disable it, you'll loose all refreshing of data, status and log. Although the network activity is always "enabled", there's not much network connectivity going around, expect that there's a connection always established.

If you disable this, you'll loose:
- refreshing of status screen (subscriptions and adapters, and their data)
- debug messages
- refresh of channel / tags when a new channel or tag is added/removed
- refresh of recordings when a new recording is added or removed

TvhClient uses the web interface that TVHeadend exposes. At the time of making such a web interface, browsers did not have a good technology to open a connection and wait for incoming data indefinitely - they overcome this problem by using something that's called comet polling: a request that waits for incoming data to arrive and that needs to be always active. The way this works is by issuing a standard HTTP request and if tvheadend has something to report, it will send data for this request. Then, a new request must be made to get new data - this means that the requests will never end, although only a small amount of data is being transferred. The notifications that tvheadend sends are essential to update new recordings, update status screen, update log and it's generally around the automatic refreshing of data. 

In the Status screen, in the upper right corner there's a button which has a spinning wheel. If that spinning wheel is active, the comet poll is running and you can stop and start it by clicking on that button. The settings screen has an option to auto start this option on program startup, which should be always enabled.
If you turn this option off, you'll loose all of this refreshing - but you won't have any additional network activity.

## What is Anonymous Statistics

Some statistics are sent to Analytics regarding the usage of the app, if you don't want this enable you can turn this option off. The statistics that are being sent are: generic device information, time taken for getting network data, screens used. No personal data is ever transmitted. You can see what type of statistics are being collected by examining the source code.

## Why can't I edit my recordings / why does editing an AutoRec entry not allow me edit every field?

Because that's not complete yet. You can add a recording by choosing the program and clicking on Record. You can also delete recordings, however you still can't edit them.

## Tvheadend User Permissions

Be sure to use a user which has ALL permissions enabled in Tvheadend!

Because TvhClient uses the web interface to access tvheadend's info, you need to use a user which has "Web Interface" - be sure to have that enabled. In order to see the Status and Log you'll also need "Admin" permissions, and to use recordings you need "Video Recorder" permissions. The only missing is "Streaming" which you also need to view the streams in vlc, thus the requirement of having all the permissions enabled for tvhclient's user. 

## Video Streaming

Download VLC from the App Store and open the stream with it!

There's also an option to use the new alpha transcoding feature from TVHeadend to stream H264/AAC MPEG-TS, compatible with iOS. Check [Tvheadend transcoding](https://github.com/zipleen/tvheadend-iphone-client/wiki/Tvheadend-Transcoding) for more info.

In the future, there could be a possibility to add VLC into TvhClient, in order to software decode the stream. Although AC3 won't be available in the US due to patent issues.

> Please read the next section to understand why software decoding with any App from the App Store is not optimal. The only optimal solution is to use the transcoding feature.

DVB streaming is mainly MPEG2 streams for SD channels and MPEG4 is used for some HD Video streaming, although the audio codec could be MPEG2, AAC or AC3. The iOS devices have limitations that only allow them to hardware decode a MP4 stream which complies with device specifications. 

In order to add video streaming, software decoding is the only solution - normally using the ffmpeg library, but it has a lot of drawbacks:
- software only decoding of MPEG2 streams (your iOS device battery will drain)
- need to pay royalties for AC3 (US)
- need to pay royalties for MPEG2
- it's slow, buggy (hangs a lot - only the latest iPad has the processing power needed to handle software decoding) and it's not polished enough

For this reasons, I won't include ffmpeg in the app. You can experiment adding ffmpeg to the app, see some instructions in the wiki https://github.com/zipleen/tvheadend-iphone-client/wiki/Kxmovie

However, there's been some work on TVHeadend to implement a transcoding feature. With transcoding, it could be possible to transcode the stream to an iOS capable stream - the stream would be directly supported by the system and hardware decoded.