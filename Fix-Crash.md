## Fix crash when starting CrystalStudio
1. Make sure you have a `settings.json`. You should be able to find it in `crys/storage/settings.json`. If you don't have one, create one. Make a new file and call it `settings.json`. Then try to start the `editor.py`. It will automatically fill in the `settings.json`
2. If the issue still exists please report this issue [here](https://github.com/JXSnack/CrystalStudio/issues) and copy the error (the entire error!)

## Fix crash at any time when in the CrystalStudio Game Editor, not the main menu
1. Go to the `editor/` folder and open the folder with the name of your game.
2. Check if these files exist: `save.json`, `editor.json` and `script.json`. Also check if your out folder exists. If not, this may cause the issue.
3. If `save.json`, `editor.json` AND `script.json` still exist, please report this issue [here](https://github.com/JXSnack/CrystalStudio/wiki/issue)