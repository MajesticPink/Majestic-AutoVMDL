<img src="assets/majestic.png" width="72" alt="Majestic AutoVMDL">

# Majestic AutoVMDL Toolset

**Windows x64 · 4.0 Beta 1 · By Majestic Pink**

Generate a CS2 character VMDL and fit a third-person body to CT weapon poses. After changing the skeleton, reopen the fitted VMDL and recalculate with the updated FBX or DMX.

Majestic AutoVMDL Toolset is an independent, community-developed tool and is not affiliated with, endorsed by, or sponsored by Valve Corporation. Counter-Strike 2 and its associated assets belong to Valve Corporation and their respective owners.

[Download the Windows build](https://github.com/MajesticPink/Majestic-AutoVMDL/releases) · [Report a bug](https://github.com/MajesticPink/Majestic-AutoVMDL/issues/new/choose) · [Lambda to CS2](https://github.com/MajesticPink/majestic-lambda-to-cs2-porting-toolset)

## Where it fits

[Lambda to CS2](https://github.com/MajesticPink/majestic-lambda-to-cs2-porting-toolset) prepares the character rig in Blender. AutoVMDL works with the exported body and its ModelDoc source. You can use either tool independently. Each has its own downloads, issues and version history.

## Quick start

1. Open **Releases** and choose `Majestic_AutoVMDL_4.0_beta1_win64.zip` under **Assets**. GitHub's automatic source archives contain the repository documentation.
2. Extract the whole ZIP outside your addon. Keep `bin`, `lib`, `Notices` and the bundled README beside `Majestic.exe`. The launcher is unsigned. Python and the desktop runtime are included.
3. Run **Majestic.exe** and open **Generate**. Save a copy first and inspect it in ModelDoc before testing in game.

| Starting point | What to do |
| --- | --- |
| Empty project | Leave the slots empty to make a Zombie Escape template. Complete the disabled mesh, group and material entries in ModelDoc. |
| Rigged body | Drop a binary FBX or binary 9 model DMX with a Lambda-style third-person `_c` skeleton. |
| Text VMDL | Load the source and its linked body. Pick **Recommended** or **Constraints only**. First-person arms stay under your control. |
| Existing 4.0 fit | Re-export the body and reopen the fitted VMDL. Recalculate in **Generate** after changing the pelvis, spine or arm rest pose. |

**Fine tune** adjusts the support hand with the trigger hand and weapon locked. **Pose library** lets you inspect individual poses. Search for **knife** to find both CT knife references.

Keep the `majesticConstraints` group and its notes intact. Place custom controls outside it and check for conflicting drivers. Check grounding, the right thumb and both grips in game. The viewport estimates joint positions.

## Moving from an early 4.0 test build

A space or hyphen in a generated constraint folder name caused ModelDoc crashes in testing. If an old file prevents the editor opening, close Workshop Tools and move the affected VMDL outside addon content. Regenerate from the original or correct the group names in a text editor. This build uses `WeaponMotion` and five other group names made of letters.

## Verification and feedback

Compare the SHA-256 of the downloaded ZIP with `SHA256SUMS.txt` on the release page. In PowerShell, run the following command in the download folder.

```powershell
Get-FileHash .\Majestic_AutoVMDL_4.0_beta1_win64.zip -Algorithm SHA256
```

For installation, component notices and source links, see the release notes and the bundled `Notices` folder. Report AutoVMDL problems here. Keep personal paths and private model files out of issues.
