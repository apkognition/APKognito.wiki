![APKognito Settings](i_apkognito-settings-example.png)

There a several basic options that come build into a dropdown card menu on the main package renamer page.

#### `Java Executable` Path

This is the path directing to the Java runtime executable. This is set every time APKognito opens. If no path is found, then this field is left blank and the user will be warned about an invalid Java path when a rename job is attempted.

#### `Output Directory` Path

This is the directory that all renamed packages are placed into. The default path is `%APPDATA%\APKognito\output`.

#### `Output APK Name`

This is the replacement company name of a package. (e.g., `com.sombody101.myapp` -> `com.newcompany.myapp`).a

#### `Copy App Files` Toggle

This option is only useful if there isn't enough space on which ever drive `%TEMP%` is defined on (usually the C drive). Disabling this toggle will _move/delete_ the source app files immediately after their use, but before the process is finished. This is to preserve drive space. But, if the renaming fails, APKognito will not reverse the process. You'll have to rebuild your project and get the original app again. A warning dialog will appear when this toggle is disabled.

#### `Push After Rename` Toggle

Each renamed package will be pushed to an ADB enabled device after being renamed. This toggle requires that platform tools is installed and a valid path is set in APKognito. You can also enter the command `:install-adb` in the Console Page to install and configure platform tools automatically.

#### `Open Advanced Options` action card

Obviously, this action card will bring you to the Advanced Renaming Options page. To learn more, go to the [Advanced Package Renaming Settings](./Advanced%20Package%20Renaming%20Settings.md) guide.