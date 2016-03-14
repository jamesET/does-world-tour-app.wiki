
1. Release build:  From project root folder run 'cordova build --release android1'
2. Move the android-release-unsigned.apk to same folder as your keystore
3. Sign the jar:  
    jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore beer-tour-release-key.keystore android-release-unsigned.apk beer_tour
4. Optimize the APK
    /dev/android-sdk-macosx/build-tools/23.0.2/zipalign -v 4 android-release-unsigned.apk BeerTour.apk

Upload to Play