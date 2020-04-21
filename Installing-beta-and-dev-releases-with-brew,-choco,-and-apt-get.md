These instructions supplement https://dart.dev/get-dart with additional details for how to install beta and dev releases with brew (on MacOS), choco (on Windows), and apt-get (on Linux). Note that on all platforms you can also download SDK archives from all channels at https://dart.dev/tools/sdk/archive.

# Installing and upgrading on macOS with Homebrew

## Installing

To install a **stable channel** release, use the `dart-beta` channel:

```terminal
$ brew tap dart-lang/dart
$ brew install dart
```

To install a **beta channel** release, use the `dart-beta` channel:

```terminal
$ brew install dart-beta
```

To install a **dev channel** release, use `--devel`:

```terminal
$ brew install dart -- --devel
```

## Upgrading

To upgrade when a new release of Dart is available run:

```terminal
$ brew upgrade dart
```

## Switching channels

When switching channels (e.g. from stable to beta), first unlink the current release:

```terminal
$ brew unlink dart
```

Then install using the command listed under Installing above.

# Installing and upgrading on Windows with Chocolatey

To use [Chocolatey][] to install a **stable** release of the Dart SDK, run this
command:

```terminal
C:\> choco install dart-sdk
```

To install a **beta** release, run this command (you'll need the exact version
number):

```terminal
C:\> choco install dart-sdk --pre --version 2.8.0.20-c-011-beta
```

To install a **dev** release, run this command:

```terminal
C:\> choco install dart-sdk --pre
```

To **upgrade** the Dart SDK, run this command
(add `--pre` to upgrade the dev release):

```terminal
C:\> choco upgrade dart-sdk
```

# Installing and upgrading on Linux with apt-get




[Chocolatey]: https://chocolatey.org

