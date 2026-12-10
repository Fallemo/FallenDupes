# FallenDupes

Find duplicate files by **content**, not by name, on **Windows and macOS** (Intel and Apple Silicon).
The interface is in Romanian.

![FallenDupes](screenshots/main.png)

## What it does

- **One folder:** finds duplicates inside a folder and its subfolders (you choose how many levels).
- **Two folders (A and B):** shows what is in both, what is only in A and what is only in B. Handy for checking a backup or an external drive.
- Compares file contents (size, then a quick hash, then a full hash). A renamed photo is still found. Two files with the same name but different content are not duplicates.
- Works for any file type: photos, music, documents, videos. Photos get a preview.
- In each group one file is kept automatically (oldest; with two folders, the one in A). You can change the rule or tick files yourself.

What you can do with the results:

- **Collect what I keep** (*Adună ce păstrez*): copies everything you keep (unique files plus one copy from each group) into a new folder, for example on a bigger drive. The folder structure is preserved, every copy is verified, nothing is overwritten (a different file with the same name becomes `name (2)`), and the originals are not touched. If it stops halfway, run it again and it carries on where it left off.
- **Move duplicates to the Trash / Recycle Bin.**
- **Move duplicates to a folder**, so you can look at them before deleting them.
- **CSV report** that opens in Excel.

## Screenshots

**Two folders, A and B:** duplicates are grouped, and the file being kept is ticked.

![Two folders](screenshots/main.png)

| Photo preview | Only in B |
|---|---|
| ![Photo preview](screenshots/photo-preview.png) | ![Only in B](screenshots/only-in-b.png) |

**Collect what I keep:** before anything is copied you see what will happen and whether it fits.

![Collect what I keep](screenshots/collect.png)

## Safety

- FallenDupes never deletes anything permanently.
- On Windows it refuses to use the Recycle Bin where Windows has none (NAS, USB sticks, memory cards), because there a delete would be permanent. Use *Move duplicates to a folder* instead.
- Before touching a duplicate it checks again that the file hasn't changed and that the copy being kept is still on disk. Every group always keeps at least one file.
- Cloud-only files (OneDrive/Dropbox "online-only") are skipped, so they aren't downloaded.

## Download

Get the zip for your system from [Releases](../../releases):

| System | File |
|---|---|
| Windows 10/11 (64-bit) | `FallenDupes-vX.Y.Z-Windows.zip`: one exe, no install needed |
| Mac with an Intel processor | `FallenDupes-vX.Y.Z-macOS-Intel.zip` |
| Mac with Apple Silicon (M1–M4) | `FallenDupes-vX.Y.Z-macOS-AppleSilicon.zip` |

macOS 12 (Monterey) or newer is required.

### First start on a Mac

The app is not notarized by Apple, so macOS blocks it the first time:

1. Unzip it and move **FallenDupes** to **Applications**.
2. Open it once. When macOS refuses, go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**. On older macOS versions you can instead right-click the app → **Open** → **Open**.
3. If macOS says the app "is damaged", run this once in Terminal:
   ```
   xattr -cr /Applications/FallenDupes.app
   ```
   If it still doesn't start on Apple Silicon:
   ```
   codesign --force --deep -s - /Applications/FallenDupes.app
   ```

### Windows SmartScreen

The exe is not code-signed. If SmartScreen warns you, click **More info → Run anyway**.

## Settings

- Windows: `%APPDATA%\FallenDupes\config.json`
- macOS: `~/.config/FallenDupes/config.json`

`log.txt` in the same folder lists every file that was moved.

## Version history

- **1.0.0**: first public release, for Windows and macOS (Intel and Apple Silicon).

## License

Free for personal, non-commercial use. All rights reserved, see [LICENSE](LICENSE).
