# Spider-Man Theme for Google TV

A red and black Android TV home screen with a Spider-Man wallpaper, rounded cards, vertical app browsing, and a four-app dock. Built on [CleanYourTV](https://github.com/Gathin23/cleanyourtv).

![Spider-Man theme on TV](screenshot.png)

## Download

Download [Spider-Man Theme for Google TV v1.0.0](https://github.com/ShahulHameed9912/Spider-Man-Theme-for-Google-TV/releases/tag/v1.0.0) and choose **Red-Hero-CleanYourTV-v1.0.0.zip** under Assets. The ZIP contains the customized APK, wallpaper, theme configuration, card banners, and installation guide.

The default dock is YouTube, JioHotstar, Netflix, and Play Store. NetMirror appears in the app grid when installed. Multi-Screen Share and Google Play Games are hidden from this launcher, but remain installed on the TV.

## Install

1. Set up [CleanYourTV](https://github.com/Gathin23/cleanyourtv) and its `tools/venv` following the upstream README. Enable Wireless debugging on your Android TV and pair your computer with ADB.
2. Extract the release ZIP. Install `CleanYourTV-Red-Hero.apk` with `adb -s TV_IP:PORT install -r CleanYourTV-Red-Hero.apk`.
3. In the upstream CleanYourTV repository, run `TV_HOST=TV_IP:PORT tools/theme.sh /absolute/path/to/extracted/release-draft/theme`.
4. Open the launcher and check the wallpaper, dock apps, and Down navigation. Choose it as Home using the upstream launcher setup instructions if desired.
5. Disconnect ADB and turn off Wireless debugging on the TV.

The APK embeds the custom card banners. Applying the theme folder to an unmodified CleanYourTV APK changes the wallpaper and layout, but will not add those card images. The `banners/` folder in the ZIP is provided for anyone rebuilding the launcher. The APK was built from CleanYourTV commit `65397b9bf05da6f33154af22911903c77cd23034`. To remove the look while keeping CleanYourTV, run `TV_HOST=TV_IP:PORT tools/theme.sh --reset`. This release does not disable TV system packages.

## Credits and rights

CleanYourTV is by Gathin and is distributed under its MIT license, included in the ZIP. The theme publisher confirmed permission to redistribute the supplied Spider-Man wallpaper. App names and marks belong to their respective owners. This independent fan customization is not affiliated with Marvel, Sony, Google, Netflix, JioHotstar, or the app publishers.
