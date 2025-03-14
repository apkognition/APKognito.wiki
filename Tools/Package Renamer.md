[what_is_smali]: https://stackoverflow.com/questions/30837450/what-is-smali-code-android
[i_apkognito_main_page]: https://raw.githubusercontent.com/Sombody101/APKognito/master/gitassets/image.png

![APKognito Package Renamer][i_apkognito_main_page]

[apk_editor_context]: https://github.com/Sombody101/APKognito/blob/master/APKognito/Utilities/ApkEditorContext.cs

The Package Renamer page internally renames Android Packages. It's not as simple as changing the name of the file in File Explorer. An APK (Android Package Kit) is like a ZIP archive file in that is stores compressed app data from Smali code, native code, to assets like images. Only top-level asset files are renamed, but not internally. Other than their file names, they remain untouched by APKognito.

The following is a process diagram showing a high-level view of how packages are renamed. Most, if not all, of the logic is stored in [ApkEditorContext][apk_editor_context].

```mermaid
flowchart TD
    n1(["App Start"]) --> n3["Await user file input(s)"]
    n3 --> n4["Validate file(s)"]
    n4 --> n5["Await rename start"] & n3
    n5 --> n6["Verify APK tools, Java installation, and configurations"]
    n6 --> n8["Install APK tools"]
    n8 --> n9["Warn user about misconfguration/errors"] & n13["Control is passed to ApkEditorContext"]
    n9 --> n5
    n7["Unpack package via apktool"] --> n10["Fetch package company name (com.company.application -&gt; company)"]
    n10 --> n11@{ label: "Begin rename on all directories under '/smali*'" }
    n13 --> n7
    n11 --> n14["Begin async rename on all Smali files"]
    n14 --> n15@{ label: "Check if 'Copy On Rename' is enabled" }
    n15 --> n16["Copy all items (assumed) assets recursively to output directory"] & n17["Move all assets to output directory"]
    n17 --> n18["Rename all applicable assets (filenames only, assets are not edited)"]
    n16 --> n18
    n18 --> n19["Pack non-asset items into APK via apktool"]
    n19 --> n20["Sign new APK via apksigner"]
    n20 --> n21["Check if cleanup is configured"]
    n21 --> n22["Remove created temporary directory"]
    n23["Move onto other selected packages"] --> n7 & n21
    n22 --> n24["Notify user of job finish"]

    n4@{ shape: diam}
    n5@{ shape: rect}
    n6@{ shape: diam}
    n8@{ shape: diam}
    n13@{ shape: braces}
    n7@{ shape: extract}
    n11@{ shape: proc}
    n14@{ shape: procs}
    n15@{ shape: diam}
    n21@{ shape: diam}
    n23@{ shape: diam}
```
