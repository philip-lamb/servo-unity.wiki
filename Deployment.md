# Dependent DLLs

Servo and the plugin both have a chain of dynamic dependencies which need to be present at runtime for the plugin to load inside Unity.

## libsimpleservo2 dependencies:

### Windows win32
```
MSVCP140.dll
VCRUNTIME140.dll
VCRUNTIME140_1.dll
ffi-7.dll
gio-2.0-0.dll
glib-2.0-0.dll
gmodule-2.0-0.dll
gobject-2.0-0.dll
gstapp-1.0-0.dll
gstaudio-1.0-0.dll
gstbase-1.0-0.dll
gstpbutils-1.0-0.dll
gstplayer-1.0-0.dll
gstreamer-1.0-0.dll
gstrtp-1.0-0.dll
gstsdp-1.0-0.dll
gsttag-1.0-0.dll
gstvideo-1.0-0.dll
gstwebrtc-1.0-0.dll
intl-8.dll
libEGL.dll
libGLESv2.dll
libcrypto.dll
libssl.dll
orc-0.4-0.dll
servo_unity.dll
simpleservo2.dll
z-1.dll
```


## GStreamer plugins

At runtime, GStreamer searches for a set of plugins.

### macOS
The plugins are:
```
```
The plugins in turn reequire these additional DLLs:
```
```

### Windows win32
The plugins are:
```
gstapp.dll
gstaudiobuffersplit.dll
gstaudioconvert.dll
gstaudiofx.dll
gstaudioparsers.dll
gstaudioresample.dll
gstautodetect.dll
gstcoreelements.dll
gstdeinterlace.dll
gstdtls.dll
gstgio.dll
gstid3demux.dll
gstid3tag.dll
gstinterleave.dll
gstisomp4.dll
gstlibav.dll
gstmatroska.dll
gstnice.dll
gstogg.dll
gstopengl.dll
gstopus.dll
gstplayback.dll
gstproxy.dll
gstrtp.dll
gstrtpmanager.dll
gsttheora.dll
gsttypefindfunctions.dll
gstvideoconvert.dll
gstvideofilter.dll
gstvideoparsersbad.dll
gstvideoscale.dll
gstvolume.dll
gstvorbis.dll
gstvpx.dll
gstwasapi.dll
gstwebrtc.dll
```
The plugins in turn reequire these additional DLLs:
```
VCRUNTIME140.dll
avcodec-58.dll
avfilter-7.dll
avformat-58.dll
avutil-56.dll
bz2.dll
ffi-7.dll
gio-2.0-0.dll
glib-2.0-0.dll
gmodule-2.0-0.dll
gobject-2.0-0.dll
graphene-1.0-0.dll
gstapp-1.0-0.dll
gstaudio-1.0-0.dll
gstbase-1.0-0.dll
gstcodecparsers-1.0-0.dll
gstcontroller-1.0-0.dll
gstfft-1.0-0.dll
gstgl-1.0-0.dll
gstnet-1.0-0.dll
gstpbutils-1.0-0.dll
gstreamer-1.0-0.dll
gstriff-1.0-0.dll
gstrtp-1.0-0.dll
gstsctp-1.0-0.dll
gstsdp-1.0-0.dll
gsttag-1.0-0.dll
gstvideo-1.0-0.dll
gstwebrtc-1.0-0.dll
intl-8.dll
libcrypto-1_1-x64.dll
libgmp-10.dll
libgnutls-30.dll
libhogweed-4.dll
libjpeg-8.dll
libnettle-6.dll
libogg-0.dll
libopus-0.dll
libpng16-16.dll
libssl-1_1-x64.dll
libtasn1-6.dll
libtheoradec-1.dll
libtheoraenc-1.dll
libvorbis-0.dll
libvorbisenc-2.dll
libwinpthread-1.dll
msvcrt.dll
nice-10.dll
orc-0.4-0.dll
swresample-3.dll
z-1.dll
```

### Windows UWP
The plugins are:
```
```
The plugins in turn reequire these additional DLLs:
```
```

## simple_servo dependencies:
