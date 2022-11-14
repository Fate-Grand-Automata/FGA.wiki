> # FGA doesn't seem to work on latest version of Nox

Make sure you're using Android 7 version of these emulators

## Nox

On Nox, FGA needs Root to work since MediaProjection doesn't seem to work.

- Make sure you're using an **Android 7** instance of Nox.
  Use [MultiDrive](https://www.bignox.com/blog/how-to-run-multiple-android-instances-with-nox-app-player/) for managing/creating Nox instances.
- Go to `More options` in the app and turn ON `Use Root for Screenshots`.
- You also need to enable `Root` from Nox's settings. See [How to root Nox](https://www.bignox.com/blog/how-to-root-nox-app-player/).

## Bluestacks

- Make sure you're running Bluestacks 5.
- Use a 32 bit Android instance
- DON'T use root for screenshots.
- Change to Compatibility Graphics Engine:
  - Open Bluestack's settings
  - Go to `Engine` tab.
  - Set `Graphics Engine` to `Compatibility`.
  - Save settings and Restart Bluestacks.
- In order to start the FGA service, rotate the screen to portrait mode first. See [this comment](https://github.com/Fate-Grand-Automata/FGA/issues/967#issuecomment-974652785) for more details.

## MEmu

- Enable Root Mode in the MEmu's `Engine` settings
- Enable `Use Root for Screenshots` under `More options` -> `Advanced`