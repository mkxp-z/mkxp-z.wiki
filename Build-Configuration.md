# Windows & Linux (Meson)

mkxp-z is mostly pre-configured with good defaults, especially if you're using the included makefiles to build instead of relying on your platform's package manager. There are obviously still cases where you may want to change them, though.

All of these options can be applied to `meson build` or `meson configure` to customize your build. For instance, to disable HTTPS, you would use `meson build -Duse_https=false` while setting up the project for the first time, or `meson configure -Duse_https=false` from the build folder after it's already been configured.

Make sure to check [Meson's info on build options.](https://mesonbuild.com/Builtin-options.html)

The macOS build uses Xcode instead of meson; you will have to modify its own settings through the .xcconfig files and Xcode's UI, aside from setting up Steam as described in its own section.

| Option              | Type    | Description                                                                                  | Default         |
| :------------------ | :------ | :------------------------------------------------------------------------------------------- | :-------------- |
| `mri_version`       | String  | Version of MRI to link with                                                                  | 3.1             |
| `mri_includes`      | String  | Path to Ruby includes for manual setup                                                       | _&lt;empty&gt;_ |
| `mri_libpath`       | String  | Path to Ruby libraries for manual setup                                                      | _&lt;empty&gt;_ |
| `mri_library`       | String  | Name of the Ruby library to link with                                                        | _&lt;empty&gt;_ |
| `cjk_fallback_font` | Boolean | Whether to use a CJK font \(WenQuanYi MicroHei\) as the fallback font. \(+4MB\)              | false           |
| `use_miniffi`       | Boolean | Whether to include the MiniFFI \(Win32API\) module.                                          | true            |
| `enable-https`      | Boolean | Whether to enable support for HTTPS. Requires OpenSSL to be installed.                       | true            |
| `workdir_current`   | Boolean | Whether to keep the current directory on startup.                                            | false           |
| `appimagekit_path`  | String  | **\(Linux Only\)** Location of AppImageTool. Used when forming an AppImage.                  | _&lt;empty&gt;_ |
| `steamworks_path`   | String  | Location of the Steamworks API SDK. Fill this if you want to include the `SteamLite` module. | _&lt;empty_&gt; |
| `steam_appid`       | String  | The application ID to use when using the Steamworks API.<sup>*</sup>                         | _&lt;empty&gt;_ |


<sup>* <i>Setting this will cause Steamshim to use `SteamAPI_RestartAppIfNecessary()` -- if no `steam_appid.txt` is present, the executable must be located in the installation folder as defined by Steam. It will also cause Steam to automatically start when the game opens, if it is not running already.</i></sup>

# macOS (Xcode)

The setup for Xcode does not currently offer for changing many settings outside of editing the settings through Xcode's own UI. For the most part, the only "easily-changed" settings are the targets, of which there are four:

| Target            | Result                                                                               |
| ----------------- | ------------------------------------------------------------------------------------ |
| Intel             | Builds mkxp-z only for Intel devices.                                                |
| Intel (Steam)     | Builds mkxp-z only for Intel devices, including support for Steam.                   |
| Universal         | Builds mkxp-z for both Intel and Apple Silicon devices.                              |
| Universal (Steam) | Builds mkxp-z for both Intel and Apple Silicon devices, including support for Steam. |

Building Universal binaries requires Xcode 12. Any versions below that can still build for Intel.

#### Steam

To build with Steam, you must [download the SDK](https://partner.steamgames.com/downloads/steamworks_sdk.zip) yourself and place its `sdk` folder within `macos/Dependencies/Frameworks/steam`. When you run `setup.command` later, it'll set it up for you. If you've already run `setup.command` once, you can just run it again after placing the folder.

Building Universal binaries with Steam support requires v1.52 or newer of the Steamworks SDK.

You probably also want to inspect `steamshim.xcconfig` and `steam_appid.txt` within the `macos/config` folder.