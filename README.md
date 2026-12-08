# QuestRipper

A Windows desktop asset ripper for Unity games on Meta Quest / Android.
Open an `.apk`, `.obb` or `.xapk` (or pull one straight off your headset), browse every asset with a live preview, and export it in a usable format.

## What it exports

| Asset | Export format | Notes |
|---|---|---|
| Textures | PNG | ASTC, ETC/ETC2, DXT/BC, RGBA, crunched; streamed `.resS` data included |
| Sprites | PNG | Cut from their texture or SpriteAtlas, atlas rotation undone |
| Meshes | OBJ | Positions, normals, UVs, vertex colours, submeshes; streamed and compressed meshes |
| GameObjects / prefabs | OBJ + MTL + PNG textures, hierarchy JSON | Whole object tree assembled with transforms and materials |
| Audio | OGG / WAV | FMOD FSB5 rebuilt to standard files (Vorbis → OGG, PCM/ADPCM → WAV) |
| Text | .txt / .json / .xml / .bytes | Detected automatically |
| Shaders | `.shader` stub + JSON | Original Properties block; compiled GPU code can't be decompiled |
| Scripts | `.cs` | Full class from IL2CPP metadata: fields + offsets, properties, every method, and what each method calls (see Code tab) |
| Materials, MonoBehaviours, animations, everything else | JSON | Full field dump |
| Fonts / Video | TTF/OTF, MP4 | Raw original files |

It also reads AssetBundles (UnityFS), Addressables bundles, `data.unity3d`, split `.split0` files, and loose `.assets` folders (PC builds work too).

## Build

1. Install **Visual Studio 2022** with the ".NET desktop development" workload (or just the .NET 8 SDK).
2. Open `QuestRipper.csproj` and press **Build** (or run `dotnet build -c Release`). NuGet downloads the libraries automatically.
3. Run it. On first launch it asks to download **classdata.tpk**, Unity's type database. Say yes.
   Quest builds don't store type information, so without this file most assets can't be read.
   If the download is blocked, get it by hand from
   https://nightly.link/AssetRipper/Tpk/workflows/type_tree_tpk/master/lz4_file.zip, unzip it, rename the `.tpk` to `classdata.tpk`,
   and put it next to `QuestRipper.exe` (or next to the `.csproj` so every build copies it).

## Use

- **File > Open game** (Ctrl+O), or drag an APK/OBB onto the window.
- **Tools > Pull a game from my Quest** (Ctrl+P) lists the apps on a connected headset and copies the APK + OBB over ADB.
  Needs `adb.exe` (Android platform-tools or Meta Quest Developer Hub) on PATH or next to the exe, plus Developer Mode on the headset.
- Pick a category on the left, search with Ctrl+F (name, type, script, container path or PathID).
- Click an asset to preview it: images, a rotatable 3D mesh view, text, JSON, or ▶ Play for audio.
- **Export selected** (Ctrl+E), **Export all shown** (Ctrl+Shift+E), or **Export > Export everything useful**.
  Failures are listed in `export_errors.txt` in the export folder.
- **Export > Export IL2CPP files** copies `libil2cpp.so` + `global-metadata.dat` for Il2CppDumper.

### Code tab (scripts)

Switch to **Code / Scripts** and press **⚡ Load code** (it loads automatically if the game has IL2CPP files).
You get every class in the game, grouped by assembly → namespace (Assembly-CSharp first; ⚙ marks MonoBehaviours).

Each class is shown as C#:
- fields with their types and memory offsets (`// 0x48`), constants and enum values with their real values
- properties, and every method signature with its RVA / file offset / address
- inside each method body, the things it does in order: managed calls (`// → Rigidbody.AddForce(Vector3, ForceMode)`),
  string literals, `typeof(...)` and field references, read from the ARM64 code
- **Show machine code** shows the full ARM64 listing with those labels next to each instruction

Search finds classes by name; turn on **Search fields & methods** to find e.g. every class with a `jumpMultiplier` field.
**Export all code** writes `Assembly/Namespace/Class.cs` for every class plus one searchable `dump.cs`.
From the Assets tab, right-click a script or MonoBehaviour → **Show class in Code tab**.

What can't come back: the original statements (if/loops/math). IL2CPP compiled them to native code; the call list is the closest readable view.
Mono builds (most PC games) still have real C#: **Export > Export Mono assemblies** and open them in dnSpy / ILSpy.

Options menu: folder-per-type, OBJ X-mirroring (on by default so models aren't mirrored in Blender),
GameObject model export, and an extra JSON dump for every asset.

## Limits

- **C# code:** Quest games use IL2CPP, so method bodies are native ARM code. The Code tab shows signatures, fields and each method's calls/strings, not the original statements.
- **Shaders:** compiled for the GPU; you get the property block and tags, not the HLSL.
- **Skinned meshes** export in bind pose; bones and animation curves are in the JSON, not in the OBJ.
- The first MonoBehaviour preview of a session can take several seconds while the IL2CPP metadata loads.

## If the Code tab says it can't read a game

The status bar shows the game's IL2CPP metadata version, and the Code tab explains the problem:
- **"newer than this LibCpp2IL supports"**: QuestRipper reads metadata v23–106 (Unity 2017 through current Unity 6).
  A higher number needs a newer `Samboy063.LibCpp2IL` package.
- **"doesn't start with the IL2CPP signature"**: `global-metadata.dat` is encrypted or obfuscated by a protection tool.
  For your own game, turn the obfuscator / protection plugin off for the build you want to inspect.
- **"The Unity version may be wrong"**: the version was stripped from the files. Reopen the game and type the real
  Unity version (e.g. `6000.0.32f1`) when asked; LibCpp2IL needs it to pick the right format.

The full error, with Unity and metadata version, is also under Tools > Show load warnings.

## Libraries

[AssetsTools.NET](https://github.com/nesrak1/AssetsTools.NET) (MIT) for the Unity file formats,
AssetsTools.NET.Texture + [AssetRipper.TextureDecoder](https://github.com/AssetRipper/TextureDecoder) for texture decoding,
AssetsTools.NET.Cpp2IL (vendored source in `Vendor/`, MIT) + [LibCpp2IL](https://github.com/SamboyCoding/Cpp2IL) pre-release.21 for IL2CPP classes and field layouts,
[Disarm](https://github.com/SamboyCoding/Disarm) for ARM64 disassembly,
[Fmod5Sharp](https://github.com/SamboyCoding/Fmod5Sharp) for audio, and the [AssetRipper Tpk](https://github.com/AssetRipper/Tpk) type database.

# Use at your own risk cloudy is NOT responsible for anything

# https://discord.gg/tHkPJdybY
