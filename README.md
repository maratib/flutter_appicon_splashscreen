# Flutter AppIcon and SplashScreen

## AppNames

**Andorid:** open `android/app/src/main/AndroidManifest.xml`

- Change the value of `android:label` (e.g MyAppName)

```xml
android:label="flutter_appicon_splashscreen"
```

**iOS:** open `ios/Runner/Info.plist`

- Change the value of `<key>CFBundleDisplayName</key>` (e.g MyAppName)

```plist
	<key>CFBundleDisplayName</key>
	<string>Flutter Appicon Splashscreen</string>
```

## AppIcons

- Lets add the `AppIcons` first
- Make the icons according to your project
- Samples present in the `assets/images` for the reference

### Add dev dependency:

```bash
# add the dev dependency to your project
flutter pub add flutter_launcher_icons --dev
```

### update 'pubspec.yaml'

- add the following at the bottom of the file.
- Note: you can specify your paths and file names.

```yaml
flutter_launcher_icons:
  android: true
  ios: true
  image_path: "assets/images/icon.png"
  adaptive_icon_foreground: "assets/images/foreground.png"
  adaptive_icon_background: "assets/images/background.png"
  remove_alpha_ios: true # important for ios app approval
```

### Run to generate the icons

```bash
dart run flutter_launcher_icons
```

**Now run your app**

[For further details about flutter_launcher_icons](https://pub.dev/packages/flutter_launcher_icons)

## SplashScreen

### Add dependency:

```bash
# add the dependency to your project
flutter pub add flutter_native_splash
```

### update 'pubspec.yaml'

- add the following at the bottom of the file.
- Note: you can specify your paths and file names.

```yaml
flutter_native_splash:
  android: true
  ios: true

  color: "#D64151"
  image: assets/images/splashscreen.png
  branding: assets/images/brandimage.png

  branding_bottom_padding_ios: 35

  color_dark: "#332828"

  android_12:
    color: "#D64151"
    color_dark: "#332828"
    image: assets/images/android12splash.png
    branding: assets/images/brandimage.png
```

### Run to generate the splashScreens

```bash
dart run flutter_native_splash:create
```

**Now run your app**

[For further details about flutter_native_splash](https://pub.dev/packages/flutter_native_splash)
