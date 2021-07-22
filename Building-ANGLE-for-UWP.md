ANGLE on Windows UWP uses a custom-compiled NuGet ANGLE package.

1. This is a recent core ANGLE version with some patches. To update the core version, first determine which version you want to update to. (Instructions at https://chromium.googlesource.com/angle/angle/+/HEAD/doc/ChoosingANGLEBranch.md recommend using OmahaProxy tool http://omahaproxy.appspot.com/ to find the Chromium version for a beta or stable release.)
2. Check out this branch from the core repo https://github.com/google/angle.git (e.g. chromium/nnnn where nnnn is the version number).  
3. Add https://github.com/servo/ms-angle/ as a remote, and check out the most recent branch `servo-master-yyyy-mm-dd`.
4. Add a new branch servo-master-yyyy-mm-dd with the current date and the previous one as root.
5. Rebase this branch onto the chosen Chromium base branch (checked out in step 2), resolving any conflicts as the rebase proceeds.
6. Follow the instructions at https://chromium.googlesource.com/angle/angle/+/refs/heads/main/doc/DevSetup.md to set up Google's toolchain (gclient, ninja, etc).
7. `python scripts\bootstap.py` -> creates `.gclient`.
8.
```
gclient sync
gn args out/Release-x64
gn args out/Release-x86
gn args out/Release-arm64
gn args out/Debug-x64 (but set is_debug = true)
gn args out/Debug-x86 (but set is_debug = true)
gn args out/Debug-arm64 (but set is_debug = true)
autoninja -C out/Release-x64
autoninja -C out/Release-x86
autoninja -C out/Release-arm64
autoninja -C out/Debug-x64
autoninja -C out/Debug-x86
autoninja -C out/Debug-arm64
```
9. Increment the version number in nuget/angle.nuspec
10.
```
nuget pack nuget/angle.nuspec -Properties Configuration=Release
nuget pack nuget/angle.nuspec -Properties Configuration=Debug -Suffix debug
```
11. Upload the resulting packages to https://www.nuget.org/packages/manage/upload
12. Push to a new servo-master-YYYY-MM-DD branch


