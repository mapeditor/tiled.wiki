## Preparing for a new release

#### For any release

* Bump the version number in `src/tiled/Info.plist`, `tiled.qbs` and `tiled.pro`
* Update the `NEWS.md` file with the main changes since the last release

#### For new feature releases

* Make sure copyright year in About Dialog is up-to-date
* Update the translation files (by running `make ts` in the `translations` folder)
* Announce the string freeze to the translators

## Making a Mac Release

First, make sure you can compile Tiled. See [[Contributing to Tiled]] for instructions on setting up and building.

Open the Terminal, and cd into the base folder of your Tiled checkout.

Run `qmake` to set up the release configuration. The following command will set it up to build in release mode:

    qmake -r CONFIG+=release

To include the auto-updater feature, add `CONFIG+=sparkle`. This requires the `Sparkle.framework` to be installed in `/Library/Frameworks`.

Use make to build it. Just in case, you can use `make clean` to make sure any old build files don't interfere with anything.

    make clean
    make

If it builds, you should have a `Tiled.app` in the bin folder. You should open it and make sure it works properly.

    open bin/Tiled.app

If everything is running smoothly, invoke the distribution script from the Terminal with the version number of the release. This bundles Qt within the app (so end users don't need Qt installed to run it), and it makes a .dmg file containing the app and related readmes and examples.

    ./dist/make-dist-mac.sh 0.16.2

The dmg will be placed in the current folder. Make sure you mount and test it in case the distribution script broke. If it works, the dmg is ready to be distributed.

#### Signing the release

For the Sparkle auto-updater to work, the release needs to be signed. The signature should be included in the AppCast file as the `sparkle:dsaSignature` attribute. It is created from the release as follows:

    openssl dgst -sha1 -binary tiled-0.16.2.dmg | openssl dgst -dss1 -sign $TILED_PRIVATE_KEY_FILE | openssl enc -base64


## Making a Windows Release

*This section was copied from [[Contributing to Tiled]] since it's relevant for making releases. However, these are not up-to-date instructions for the current process of making a release!*

### Building Tiled with the Qt Creator and Qt 5.0.1 with MinGW on Windows systems

Since the libraries and the structure of Qt have changed with the new release there are some more dependencies to be resolved. Once Tiled is being run out of Qt Creator it will work out of the box, but if you try to run it by directly invoking the executable errors will pop up. You have to copy and paste the following dll files from the `QT_DIR\5.0.1\mingw47_32\bin` directory into the root directory where the executable can be found:
* `icudt49.dll`
* `icuin49.dll`
* `icuuc49.dll`
* `libEGL.dll`
* `libgcc_s_sjlj-1.dll`
* `libGLESv2.dll`
* `libstdc++-6.dll`
* `libwinpthread-1.dll`
* `Qt5Core.dll`
* `Qt5Gui.dll`
* `Qt5OpenGL.dll`
* `Qt5Widgets.dll`

To use the delay-loaded dlls you have to copy the files from `QT_DIR\5.0.1\mingw47_32\plugins\imageformats` to `plugins\imageformats`. It is recommended to include all files without the `d` suffix that is using `qjpeg.dll` and not `qjpegd.dll`.

Since Qt 5 you have to copy `qminimal.dll` and `qwindows.dll` from `QT_DIR\5.0.1\mingw47_32\plugins\platforms` to `plugins\platforms`. The last file to be created is `qt.conf` in the root directory with the following contents

```
[Paths]
Plugins = plugins
Translations = translations
```

