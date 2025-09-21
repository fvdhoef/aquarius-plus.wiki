# LOAD TRACK

**TYPE:** _plusBASIC v???_ System statement

**FORMAT:** LOAD TRACK "songfile.pt3" `

_Coming soon._


# PLAY TRACK 

**TYPE:** _plusBASIC v???_ System statement

**FORMAT:** PLAY TRACK 

**Action:** The PLAY TRACK statement is used to play music files in the background while other plusBASIC commands continue to execute (asynchronously). 

**Notes:**
* Due to the complexities of system interrupts, the PLAY TRACK command only supports 3-voice songs (or the first three voices from a multi-part song).
* Music is played on the FIRST virtual AY-3-8910 (PSG1). PSG2 is still available for additional AY calls, but performance may be degraded.

<details><summary>Examples</summary>

```
PLAY TRACK
```

> Plays the currently loaded song file asynchronously (in the background) as other plusBASIC commands are processed. Issuing another `PLAY TRACK ` command while the song is playing causes the song to restart from the beginning.

</details>

***

**FORMAT:** PLAY TRACK _filespec_

_Coming soon._

***
# LOOP TRACK

**TYPE:** _plusBASIC v???_ System statement

**FORMAT:** LOOP TRACK

_Coming soon._

***
# PAUSE TRACK

**TYPE:** _plusBASIC v???_ System statement

**FORMAT:** PAUSE TRACK

**Action:** Pauses the currently loaded and playing track file.

***
# RESUME TRACK

**TYPE:** _plusBASIC v???_ System statement

**FORMAT:**  RESUME TRACK

**Action:** Resumes playing of the currently loaded track file from the point at which is was previously paused.

***
# STOP TRACK

**TYPE:** _plusBASIC v???_ System statement

**FORMAT:**  STOP TRACK

**Action:**  Stops and "rewinds" the currently loaded and playing track file to the beginning, but does not play the song.

***
# SET TRACK FAST

**TYPE:** _plusBASIC v???_ System statement

_Coming soon._

***
# SET TRACK LOOP

**TYPE:** _plusBASIC v???_ System statement

_Coming soon._

***
# SET TRACK SPEED

**TYPE:** _plusBASIC v???_ System statement

_Coming soon._

***
# TRACKFAST

**TYPE:** _plusBASIC v???_ System function

_Coming soon._

***
# TRACKLOOP

**TYPE:** _plusBASIC v???_ System function

_Coming soon._

***
# TRACKSPEED

**TYPE:** _plusBASIC v???_ System function

_Coming soon._

***
# TRACKSTATUS

**TYPE:** _plusBASIC v???_ System function

_Coming soon._
