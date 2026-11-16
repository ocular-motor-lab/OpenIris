# Sample videos

`JorgeLeft.mp4` and `JorgeRight.mp4` are about 40 seconds of the left and right eye, recorded at
100 Hz with a mirrored camera. OpenIris includes them: the build copies them to the `SampleVideos`
folder next to `OpenIris.exe`, where the **Simulation** eye tracking system plays them, and the tests
use them.

The full quality recordings, `JorgeLeft.avi` and `JorgeRight.avi` (about 335 MB each), are too large
for git. If you have them, put both here (git ignores them): the build copies them to `SampleVideos`
too, and Simulation plays them instead.

The MP4s are made from the full quality recordings, compressed lightly enough to keep the fine
texture of the iris that torsion is measured from (about 14 MB each). The earlier, smaller MP4s
(about 1.3 MB) moved the iris in jerks every 4 frames, which made torsion noisy. Their first frame is
repeated, so frame numbers match the earlier MP4s and `sample-data`:

```
ffmpeg -i JorgeLeft.avi -vf "format=gray,tpad=start=1:start_mode=clone" -frames:v 3962 -r 99 \
  -c:v libx264 -preset slow -crf 12 -bf 0 -pix_fmt yuv420p -color_range tv -movflags +faststart JorgeLeft.mp4
```

`Jorge-iPhone.MOV` is 20 seconds of the whole face, filmed with an iPhone (1920×1080, 30 fps). Play
it with the **Webcam** eye tracking system (Play video) to demo webcam tracking: the Webcam face
window shows the face mesh and the eye images cut out of it. The build copies it to `SampleVideos`
too, so it comes with OpenIris.

[`sample-data`](../sample-data) has the output of processing these videos.
