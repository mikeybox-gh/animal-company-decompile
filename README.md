# Animal Company decompile

Decompiled code of the Animal Company game client, one release per game version, for SteamVR (Windows) and for the
Quest APK. Get the newest one from [Releases](../../releases/latest).

Files of a release (`<version>` is the full game version, for example `1.105.1.4398`):

| File | What it is |
|---|---|
| `steamvr-decompile-<version>.zip` | the SteamVR game decompiled (`GameAssembly.dll`) |
| `quest-apk-decompile-<version>.zip` | the Quest game decompiled (the APK's `libil2cpp.so`) |
| `steamvr-frida-symbols-<version>.zip` | the il2cpp export map of the SteamVR game and `frida-il2cpp-bridge` |
| `quest-apk-frida-symbols-<version>.zip` | the il2cpp export map of the Quest game and `frida-il2cpp-bridge` |
| `release-notes-steamvr-<version>.md` | what changed in this version on SteamVR (unofficial) |
| `release-notes-quest-apk-<version>.md` | the same for the Quest APK |

In a decompile zip:

- `ns_<Namespace>.c`: Hex-Rays pseudocode of every method whose class is in that namespace
- `index.tsv`: one row per method (name, RVA, address, size, result)
- `_SUMMARY.txt`: totals of the run
- `README.txt`: the game version and the SHA-256 of the binary the code was made from

Releases before 1.105.1.4398 carry the SteamVR decompile as `<version>.zip` and both maps in `frida-symbols-<version>.zip`.
