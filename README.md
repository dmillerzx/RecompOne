# RecompOne — Android Handheld Runtime Fork

> [!NOTE]
> **Downstream Android Runtime Fork**: This repository is a downstream fork maintained by [dmillerzx](https://github.com/dmillerzx) supporting **[SymphonyRecomp-Ultimate-Android](https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android)** on native Android (`arm64-v8a` / `net10.0-android`) handhelds such as the **Retroid Pocket 5**.
>
> * **Upstream Project**: Core PS1-to-.NET static recompilation and runtime architecture live upstream at [sergiomanzur/RecompOne](https://github.com/sergiomanzur/RecompOne) (originally **BlackLabelHQ/RecompOne**).
> * **Issue Reporting**: Please report issues specific to the Android Ultimate port on [dmillerzx/SymphonyRecomp-Ultimate-Android/issues](https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android/issues).

---

### What Makes This Fork Different

| Feature | Android Handheld Implementation |
| :--- | :--- |
| **On-Demand Overlay Swaps** | Allows dynamic overlay swaps (`bo4`/weapon overlays) across shared base addresses for *Castlevania: SotN Ultimate v1.5* |
| **GLES 3.0 & Adreno 650 Fixes** | Reattaches `_presentTex` to `_presentFbo`, clamps cross-buffer `offY` in `GlCore.PresentDisplay`, and strips `noperspective` for Adreno stability |
| **60 FPS Frame Pacing** | Removes per-flush `GlDiag` logcat spam and `glReadPixels` GPU stalls, and widens `WaitVBlanks` sleep margin (`4.0ms`) |
| **True 16:9 Display Metrics** | Uses `WindowManager.MaximumWindowMetrics` / `Display.GetRealMetrics` for exact `1.778` (`1920x1080`) aspect detection |

---

## How It Works

Static recompilation recreates the internal state of the PS1 hardware ahead of time instead of interpreting instructions at runtime. `RecompOne` translates MIPS operations into C# operating on a `CpuContext` and memory interface, while `RecompOne.Runtime` simulates BIOS functions, MMIO, GPU commands, and CD-ROM access—requiring no BIOS or proprietary Sony files.

## Building

`RecompOne` targets **.NET 10** (`net10.0` and `net10.0-android`):

```powershell
dotnet build RecompOne.Recompiler/RecompOne.Recompiler.csproj -c Release
dotnet build RecompOne.Runtime/RecompOne.Runtime.csproj -c Release -f net10.0-android
```

## Upstream Project & Credits

- **[sergiomanzur/RecompOne](https://github.com/sergiomanzur/RecompOne)** & **BlackLabelHQ** — PS1 static recompiler and .NET runtime.
- Inspired by **[N64Recomp](https://github.com/N64Recomp/N64Recomp)** and **[XenonRecomp](https://github.com/hedge-dev/XenonRecomp)**.
