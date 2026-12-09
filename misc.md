* run riverpod codegen - dart run build_runner build -d
* generate l10n - flutter gen-l10n
* apple developer - https://developer.apple.com/
* appstore connect - https://appstoreconnect.apple.com/
* generate base64 - base64 -i <input-file> > <output-file>
* generate splash - dart run flutter_native_splash:create

adb push icon1.png /storage/emulated/0/Download/
adb shell content insert --uri content://media/external/images/media \
--bind _data:s:/storage/emulated/0/Download/icon1.png \
--bind mime_type:s:image/png