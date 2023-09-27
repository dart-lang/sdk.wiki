## Purpose

Building the Dart require a prebuilt Dart SDK, which is downloaded into the build checkout as part of the checkout process. The SDK is downloaded into tools/sdks/[linux,win,mac]/dart-sdk via CIPD. It will usually be a recent version of Dart.

## Architectures

To get the correct executable, the function CheckedInSdkExecutable() in tools/utils.py can be called.
To check that there is a working executable for your platform, you can call CheckedInSdkCheckExecutable(), which returns true if the found executable is working.
CheckedInSdkPath() is also available.