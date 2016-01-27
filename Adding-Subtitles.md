To add subtitles to a video on the site, all that is required is a correctly timed .ass file and the font files (currently only accepted in .woff format) used by it. We also like to know who originally created the subtitles so that we can attribute them correctly.

## Ripping Subtitles
The easiest way to get these files is to rip them from a soft-subbed version of the video in .mkv format. This guide assumes you'll be using ffmpeg to do this.

`ffmpeg -y -dump_attachment:t "" -ss <start of opening or ending in hh:mm:ss.cc format> -i <source video> -t <duration of opening e.g. 90> <output .ass file>` will dump any fonts in the video and write out the .ass file.
Please attempt to get the start time as close as possible (ideally down to the exact frame) to the video on the site. If it's not quite correct, you can adjust the times with our custom `TimeOffset` .ass setting. It goes in the [Script Info] section, and looks something like

`TimeOffset: 0.5`

The number represents the number of seconds to advance the subtitles by. In this example, the subtitles would appear 0.5s earlier than stated. A negative number would delay the subtitles by that many seconds.

### Determining which fonts to keep
If you run the above command on a full episode of a show, ffmpeg will dump all fonts used by the episode, not just in the opening or ending. To determine which is which, open the .ass file in your plaintext editor of choice (e.g. notepad), and look for the `[V4+ Styles]` section near the top of the file.

You should see a set of lines that look like

`Style: index op1 jap,Rogers,30,&H00CBC58E,&H009898E0,&H00D7FDFF,&H00000000,0,0,0,0,100,100,0,0,1,2,0,8,10,10,20,1`

The second comma-separated entry in each line ("Rogers", in this case) is the name of the font used for that style.
All you can do now is use your intuition to work out which lines here correspond to styles in the opening, and then work out which font file corresponds to the font in that style. As an example, a font called "Challenge Extra Bold" might be stored as "CHALLXBD.TTF".

Fonts can also be changed in the [Events] section of the .ass file with the `\fn` override, so look for this as well.

## Adding files to be QA'ed

Zip up the .ass file and the font files and upload them somewhere public, then contact us in our IRC channel, #aniop on the Rizon network (which can be accessed [here](https://openings.moe/hub/chat.php)).

## Installing and activating subtitles (only staff need to worry about this)
[TODO/IN PROGRESS]  
Put the subtitles in /var/www/html/subtitles and the fonts in /var/www/html/assets/fonts.
**BACK UP fonts.css* by copying it to fonts.css_ or some suitable temporary name
While in the /var/www/html/CSS directory run `find \( -iname "*.ttf" -o -iname "*.otf" \) -exec sh ../cssgen.sh fonts.css {} +` to update the fonts.css file with the new fonts you added. If this fails for any reason, restore the backup immediately (`cp fonts.css_ fonts.css`) and let maj160 know.

Finally, add `"subtitles" => "<sub group>"` to names.php in the entry for the relevant video. Bear in mind that forgetting to move a comma or a bracket *will* crash the entire site, so make sure you know what you're doing. (This applies whenever editing names.php, but I repeat it here for emphasis.)

Please bug maj160 about making this safer, quicker, easier and more atomic. Subtitles are not guaranteed to look the same as they do in a conventional media player, but they should look /watchable/. If there are any big discrepancies between the two for your .ass file, let him know.

A full list of supported features can be found [here](https://github.com/AniDevTwitter/animeopenings/wiki/Subtitle-Features).