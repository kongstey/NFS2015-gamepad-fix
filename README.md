# NFS2015-gamepad-fix
Fixed PROFILEOPTIONS_profile for NFS 2015 — disables wheel-type keybindings that conflict with gamepad input

If your gamepad controls in Need for Speed (2015) feel broken — the car turns by itself, brakes also steer the car, the camera jerks, gears shift randomly — use this fixed profile.

## How to install

1. Close the game and the launcher (EA App / Steam).
2. Back up your current `PROFILEOPTIONS_profile`.
3. Copy `PROFILEOPTIONS_profile` from this repo to: Documents\Need For Speed\settings\

If your Documents folder is synced with OneDrive, look here instead: OneDrive\Documents\Need For Speed\settings\

Can't find it? Just search your drive for `PROFILEOPTIONS_profile` or `Need For Speed\settings`.

4. Copy `PROFILEOPTIONS_profile` from this repo into that `settings` folder, replacing the existing file.
5. Start the game.

That's it — the gamepad should work properly now.

## Note

Replacing the file resets graphics and audio settings. If you want to keep them, open both files in a text editor and copy only the `GstKeyBinding` and `GstInput` sections from the fixed file into yours.
