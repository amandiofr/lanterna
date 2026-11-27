# Lanterna — technical notes

## The icon

`icon.ps1` draws the launcher icon (white screw-in bulb on yellow):

```
powershell -File icon.ps1 -out app\src\main\res\mipmap-xxxhdpi\ic_launcher.png -S 192
```

## Build and install

```
gradlew assembleRelease
adb install -r app\build\outputs\apk\release\app-release.apk
```
