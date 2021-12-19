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
- Change to Compatibility Graphics Engine:
  - Open Bluestack's settings
  - Go to `Engine` tab.
  - Set `Graphics Engine` to `Compatibility`.
  - Save settings and Restart Bluestacks.
- In order to start the FGA service, rotate the screen to portrait mode first. See [this comment](https://github.com/Fate-Grand-Automata/FGA/issues/967#issuecomment-974652785) for more details.

#### Running FGA on 64-bit

You'll need to enable root mode in Bluestacks and FGA:
1. Close Bluestacks
2. Open `C:\ProgramData\BlueStacks_nxt\bluestacks.conf` with an editor
3. Look for lines ending with `.enable_root_access="0"`, one for each Bluestacks instance. Set all of them to `"1"`.
4. Change `bst.feature.rooting="0"` to `bst.feature.rooting="1"`
5. Save the file
6. Right click on the file, mark the file as `Read only`
7. Start Bluestacks again
8. Open FGA and enable `Use Root for Screenshots` under `More options` -> `Advanced`

If you want to make changes to a Bluestacks instance, for example change the resolution, you will have to disable `Read only` again, change the settings, and then do steps 4 to 7 again.

## MEmu

Just enabling `Use Root for Screenshots` under `More options` -> `Advanced` should be enough, MEmu comes pre-rooted.