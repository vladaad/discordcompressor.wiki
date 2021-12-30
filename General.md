```json
"General": {
	"FFmpegExecutable": "ffmpeg",
	"FFprobeExecutable": "ffprobe",
	"QaacExecutable": "qaac64",
	"FDKaacExecutable": "fdkaac",
	"BatchModeThreads": 2,
	"OutputSuffix": "-%smb"
},
```
### Executables
This sets the location of each executable if it's different from the default.
### BatchModeThreads
The maximum amount of encoding threads to use for batch mode. You should set this so that your CPU is fully saturated, going above that has very little or no benefit.
### OutputSuffix
Suffix to append to the filename. `%s` is a placeholder for size in megabytes.