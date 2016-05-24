## Regular method:

**For openings.moe staff or people with a similar server setup, refer the the second option**

* Encode your video to a streamable format, I'd recommend either h.264 or VP9 video. (If you're submitting the video to openings.moe, it must be a VP9 video file, check [the video encoding page for details](https://github.com/AniDevTwitter/animeopenings/wiki/Encoding-videos)) NOTE: Openings.moe does not accept h.264, only use this if you're hosting your own copy.
* Upload your video to the "video" folder (Create it if it doesn't exist)
* Fill in the information related to the video in names.php

## Openings.moe method

Openings.moe uses multiple reverse proxies along with GeoDNS to deliver videos from a server that's close to you. Also to increase performance and balance the server load.  
Unfortunately this somewhat messes with the upload process a slight bit.

**The regular method will work most of the time, however this is the recommended method when using a CDN like openings.moe does**

* Take the video that passed [QA](https://github.com/AniDevTwitter/animeopenings/wiki/QA)  
* Upload it to the "tocopy" folder
* When the upload finishes leave the file there
* Open names.php and fill in the needed information, then save it.
* Move the video from the "tocopy" folder over to the "video" folder.

This is to avoid making the CDN cache half uploaded/corrupt videos around the world.