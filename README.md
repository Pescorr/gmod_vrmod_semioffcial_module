# VRMod Semiofficial Module (v103)

Enhanced C++ module for [VRMod](https://steamcommunity.com/workshop/filedetails/?id=1678408548) (Garry's Mod VR).

Built from the original open-source VRMod module by **catse** (zlib license).

## What this adds

- **Keyboard input emulation from VR controllers** — send real keyboard input to Garry's Mod from VR. Game modes like TTT that only respond to keyboard input should now be playable in VR.
- **OpenVR 2.15.6 SDK headers** — upgraded from 2019 OpenVR 1.2.10 (`IVRSystem_026`, `IVRCompositor_029`, `IVROverlay_028`, `IVRInput_011`, etc.).
- **VR Overlay API** — `CreateVROverlay`, `DestroyVROverlay`, `OverlayControl`, `SetOverlayTexture`, `ShareOverlayTextureBegin`, `ShareOverlayTextureFinish`.
- **Frame Timing & Performance API** — `GetFrameTiming`, `GetFrameTimeRemaining`, `IsMotionSmoothingEnabled`, `ShouldApplicationPause`, `ShouldApplicationReduceRenderingWork`, `VRSuspendRendering`, `FadeToColor`.
- **Tracking, Skeletal & Device Property API** — `GetSkeletalBoneData`, `PollNextEvent`, `GetTrackedDeviceClass`, `IsTrackedDeviceConnected`, `GetFloatTrackedDeviceProperty`, `GetInt32TrackedDeviceProperty`, `GetStringTrackedDeviceProperty`.
- **SubmitSharedTexture stability fixes** — 100ms timeout guard on GPU event query flush (prevents infinite hang) and null check before `VRCompositor()->Submit`.

## Download

Download pre-built Windows binaries from [Releases](../../releases) or the `release/` folder:
- `gmcl_vrmod_win32.dll` — for 32-bit Garry's Mod
- `gmcl_vrmod_win64.dll` — for 64-bit Garry's Mod (x86-64 branch)

### Installation
1. Download the DLL matching your Garry's Mod version
2. Place it in `GarrysMod/garrysmod/lua/bin/` (create the folder if it doesn't exist)
3. Restart Garry's Mod

**Note:** This replaces your existing VRMod module. To revert, reinstall the original VRMod or x64 module.

## Building from source

### Windows
Requires Visual Studio 2019/2022 with C++ Desktop Development workload.
```
build.bat
```
Output: `install/GarrysMod/garrysmod/lua/bin/gmcl_vrmod_win32.dll` and `gmcl_vrmod_win64.dll`

### Linux
Push to GitHub and the Actions workflow (`.github/workflows/build.yml`) will build automatically.
Download the artifacts from the Actions tab.

## Compatibility

- Works with original VRMod and semiofficial fork
- Works on both Normal and x86-64 branch of Garry's Mod
- API-compatible with existing VRMod Lua code

## License

- Module source: zlib License — see [LICENSE](LICENSE) (Original software copyright (c) 2019 Catse; modified by the vrmod_semioffcial project, 2026)
- OpenVR headers: BSD-3-Clause License — see [deps/openvr/LICENSE_openvr.txt](deps/openvr/LICENSE_openvr.txt)

## Related

- [VRMod Semiofficial (Steam Workshop)](https://steamcommunity.com/sharedfiles/filedetails/?id=2780083257)
- [VRMod Semiofficial (GitHub)](https://github.com/Pescorr/Gmod-VRMod-Semioffcial)
- [Original VRMod (Steam Workshop)](https://steamcommunity.com/workshop/filedetails/?id=1678408548)
