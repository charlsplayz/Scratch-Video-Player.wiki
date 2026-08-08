#### Q: How does the new numbering scheme work?
A: It's basically the Minecraft Bedrock Numbering scheme, before it was changed. You can see how it works below:

**r**.**MM**.**mmh**.**pp**

**r** = Release: 0 for alpha, 1 for post release

**MM** = Current Major Update

**mm** = Current Minor Update

**h** = current patch/hotfix, increased when fixing minor bugs

**pp** = Current Preview (this will be useful in the future, for now it's not used)

***

#### Q: How come the iframe extension was replaced by YT Operations?
A: It actually was because of a lot of different things.
First of, the iframe extension was very janky. If I wanted to resize the YouTube window, it would completely restart the video.
Using the Built-in Resize functions made scroll bars appear on the sides, and it would break the player window.
I was already Using the YouTube Operations extension for fetching Video Information, such as the description and the Like/Dislike count.
It just made sense to ditch iframe, especially since I wasn't using it for anything else, and it was probably better if I had one less extension loaded.

***

#### Q: How do you render the videos?
A: The Videos Extension allows me to show videos from direct download URL's, and the Files extension allows me to load local files as URLs that the extension can read.

***

#### Q: How is the waveform rendered?
A: When loading an Audio File using the SharkTunes V3 extension, it allows me to view the raw sound of a video at a specific time.
It uses that to draw the waveform by stretching a static image.

***

#### Q: Why are there two different waveforms?
A: There are two different types of channels. Mono, which is single channel, and Stereo, which uses two.
The waveform checks if an audio file is Mono or Stereo, and applies a different waveform depending on what type it is.
This is more of a stylistic choice rather than a practical one, but it looks really nice.

***

#### Q: The about section shows the wrong version number!!!
A: GET OFF MY BACK
When updating, I mostly focus on actually adding features, and there may be times when the Version number shows the previous version.
Don't make a bug report for it, as it's just a waste of time

***

#### Q: SoundCloud is Down!
A: The SoundCloud API may be down sometimes, I have no control over it. The only thing I can do is let you know.

***

#### Q: Why are there Two Logos?
A: I'm trying to decide which one looks better...
