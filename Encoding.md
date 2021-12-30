```json
"Encoding": {
	"HalveDownFPS": false,
	"SizeTargetMB": 8,
	"BitrateTargetMult": 1,
	"BitrateLimitMax": 10000,
	"BitrateLimitMin": 500,
	"BitrateTargets": [
		{
			"Limits": [
				{
					"Focus": "framerate",
					"VResMax": 1080,
					"FPSMax": 60
				},
				{
					"Focus": "resolution",
					"VResMax": 1080,
					"FPSMax": 30
				}
			],
			"BitrateMin": 6500,
			"Encoder": "x264",
			"AudioEncoder": "aac",
			"Preset": "fast"
		},
	"Encoders": [
		{
			"Name": "x264",
			"Encoder": "libx264",
			"CodecName": "h264",
			"Pixfmt": "yuv420p",
			"Options": "-aq-mode 2",
			"Keyint": 10,
			"PresetCmd": "-preset",
			"TwoPass": true,
			"PassCmd": "-pass",
			"Container": "mp4"
		}
	],
	"AudioEncoders": [
		{
			"Name": "aac",
			"Type": "qaac",
			"Encoder": "",
			"CodecName": "aac",
			"Options": "-V 64",
			"UsesBitrate": false,
			"MaxBitrate": 144,
			"MinBitrate": 96,
			"BitratePerc": 10
		}
	]
```
### HalveDownFPS
Will halve the FPS instead of capping it. For example, will cap 72fps to 36fps instead of 60fps.
### SizeTargetMB
Sets the size target in megabytes
### BitrateTargetMult
Applies to bitrate targets specified below, will multiply `BitrateMin` by said number.
### BitrateLimitMax, BitrateLimitMin
Will set the maximum bitrate and minimum bitrate to use.
## BitrateTargets
An array of bitrate targets.
### Limits
These are resolution and FPS limits, you can specify as many as you like. The limit is chosen either by `-focus` or selected according to FPS - a 24fps video will use the limit that's equal to or higher than 24fps.
#### Focus
This is an arbitrary string by which the limit will be chosen using `-focus`. Optional
#### VResMax
Sets the maximum vertical resolution. The maximum horizontal resolution is set accordingly - for example, 1920 pixels for a maximum vertical resolution of 1080.
#### FPSMax
Sets the maximum allowed FPS.
### BitrateMin
Minimum bitrate for the bitrate target. For example, 6500kbit to the next highest limit, in this case it's the top limit so it'll always be used above 6500kbit.
### Encoder/AudioEncoder
Selects the encoder defined in `Encoders`/`AudioEncoders` by name.
### Preset
Selects the preset for the chosen encoder.
## Encoders
### Name
String to identify the encoder, can be anything.
### Encoder
The actual encoder as used in ffmpeg
### CodecName
The codec that the encoder encodes. **Needed for automatic video passthrough**
### Pixfmt
The pixel format that you want the encoder to encode in.
### Options
Encoding options for the encoder
### Keyint
Keyframe interval in seconds
### PresetCmd
The argument used for the preset
### TwoPass
Encode in 2 passes or not. (Always do this unless you're using hardware encoders)
### PassCmd
Argument used for 2-pass
### Container
What container to store the video in
## AudioEncoders
### Type
`qaac`, `fdkaac` or `ffmpeg`. Use qaac or fdkaac if you can, as they're much higher quality then FFmpeg's AAC encoder.
### Encoder
Encoder selection if using ffmpeg to encode audio
### UsesBitrate
Disable if you use encoders with TVBR/q modes. the target bitrate for video will still be accurate despite this
### MaxBitrate, MinBitrate, BitratePerc
Sets the maximum and minimum bitrate. BitratePerc is the % of the total bitrate to use for audio. `MaxBitrate` also sets the maximum allowed bitrate for audio passthrough, so still set this if you're using TVBR/q