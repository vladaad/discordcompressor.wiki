```json
"General": {
	"TargetSizeMB": 25,
	"Hwaccel": "auto",
	"FFmpegExecutable": "ffmpeg",
	"FFprobeExecutable": "ffprobe",
	"QaacExecutable": "qaac64",
	"FDKaacExecutable": "fdkaac",
	"FHGaacExecutable": "fhgaacenc",
	"OutputSuffix": "-%smb",
	"AutoUpload": false,
	"UploadService": "catbox",
	"UploadMaxMB": 100,
	"UploadMaxBitrate": 3500,
	"UploadEmbedLink": true
},
```
### Hwaccel
Type of hardware acceleration to use for decoding. `auto` lets FFmpeg automatically select the best type of hardware acceleration.
Manually selecting `cuda` is usually faster for NVIDIA GPUs.
`none` disables hardware decode.
### Executables
This sets the location of each executable if it's different from the default.
### OutputSuffix
Suffix to append to the filename. `%s` is a placeholder for size in megabytes.
### Upload settings
* `AutoUpload` - automatically uploads all encoded files
* `UploadService` - so far, just catbox
* `UploadMaxMB` - maximum filesize for upload
* `UploadMaxBitrate` - maximum bitrate for upload. Will reduce filesize. Keep in mind, Catbox only reaches download speeds of around 5mbit. Any more will make the playback choppy for viewers.
* `UploadEmbedLink` - automatically uses embeds.video to make AV1 embed on Discord.