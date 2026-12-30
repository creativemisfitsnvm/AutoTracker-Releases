# AutoTracker

A Windows app that tracks the camera, and an object if you give it a matte, and hands you a ready-to-open Blender or Cinema 4D scene.
This page only holds the finished releases.

## Install

1. Download [AutoTracker-Setup.exe](https://github.com/creativemisfitsnvm/AutoTracker-Releases/releases/latest/download/AutoTracker-Setup.exe).
2. Run it and press **Install**. No administrator needed. It downloads about 810 MB once, and takes 610 MB on the drive.
3. If Windows says "Windows protected your PC", choose **More info**, then **Run anyway**. It says so because the installer isn't signed.

After that the app updates itself: it looks for a new release when it opens and every 4 hours, and shows **Restart to update**.

The app can also make mattes, with Meta's AI model SAM 3 on your own PC. That is an extra download of about 6 GB, which only starts when you
ask for it, and needs an NVIDIA graphics card.

It measures lenses that zoom during a shot, keeps a library of your lenses (film a checkerboard once with each), and can suggest what to try
when a track fails.

You need 64-bit Windows 10 or 11, and [Blender](https://www.blender.org) and/or Cinema 4D to open the scenes. More free memory makes it faster. The camera of a
5-second 4K shot takes about 5 to 15 minutes, or 2 to 8 with **Fast** ticked.

## Privacy

Everything runs on your own PC, the AI model too. Footage, mattes and results never leave it. Looking for updates sends nothing about you or your shots.

## Licences

AutoTracker is all rights reserved, except for its two Blender scripts, which are GPL 3 or later. COLMAP, GLOMAP and FFmpeg are fetched from
their makers during the installation. SAM 3 comes under Meta's SAM License, which you are asked to accept before it is downloaded.
[LICENCES.txt](LICENCES.txt) says what comes from where, and whose it is.
AutoTracker began as an extension of [polyfjord](https://youtube.com/polyfjord)'s AutoTracker batch script. Thank you!
