# FallenDupes

Find duplicate files by **content**, not by name, on **Windows and macOS** (Intel and Apple Silicon).
The app speaks **English and Romanian**: switch with the RO / EN toggle in the top right.

**[English](#english)** · **[Română](#română)** · **[Download / Descarcă](../../releases/latest)**

![FallenDupes](screenshots/main.png)

---

## English

### What it does

- **One folder:** finds duplicates inside a folder and its subfolders (you choose how many levels).
- **Two folders (A and B):** shows what is in both, what is only in A and what is only in B. Handy for checking a backup or an external drive.
- Compares file contents (size, then a quick hash, then a full hash). A renamed photo is still found. Two files with the same name but different content are not duplicates.
- Works for any file type: photos, music, documents, videos. Photos get thumbnails and a preview.
- In each group one file is kept automatically (oldest; with two folders, the one in A). You can change the rule or tick files yourself.

What you can do with the results:

- **Collect what I keep:** copies everything you keep (unique files plus one copy from each group) into a new folder, for example on a bigger drive. The folder structure is preserved, every copy is verified, nothing is overwritten (a different file with the same name becomes `name (2)`), and the originals are not touched. If it stops halfway, run it again and it carries on where it left off.
- **Merge folders** (two folders): copies into the folder on the drive with more space only what it is missing from the other one, into the same subfolders, so the two folders become one. What is already there, even under another name, is not copied again. Every copy is verified, nothing is overwritten, and the other folder is not touched.
- **Recycle Bin / Move to Trash.**
- **Move duplicates to a folder**, so you can look at them before deleting them.
- **CSV report** that opens in Excel.

| Photo preview | Only in B |
|---|---|
| ![Photo preview](screenshots/photo-preview.png) | ![Only in B](screenshots/only-in-b.png) |

**Merge folders:** you choose which folder to merge into (the one with more free space is suggested), then see what will be copied.

![Merge folders](screenshots/merge.png)

**Collect what I keep:** before anything is copied you see what will happen and whether it fits.

![Collect what I keep](screenshots/collect.png)

### Updates

The **Updates** button at the top right looks for a new version on GitHub. With **Check automatically** ticked, it does this at start and every few hours. When there is a new version the button turns green: click it to see what's new, then **Update now**. The new version is downloaded, its SHA-256 is checked, the app is replaced and restarts, and your settings stay. On a Mac the app must be in a folder you can write to (Applications is fine). Versions older than 1.1.1 have to be replaced once by hand.

### Safety

- FallenDupes never deletes anything permanently.
- On Windows it refuses to use the Recycle Bin where Windows has none (NAS, USB sticks, memory cards), because there a delete would be permanent. Use *Move duplicates* instead.
- Before touching a duplicate it checks again that the file hasn't changed and that the copy being kept is still on disk. Every group always keeps at least one file.
- Cloud-only files (OneDrive/Dropbox "online-only") are skipped, so they aren't downloaded.

### Download

Get the zip for your system from [Releases](../../releases/latest):

| System | File |
|---|---|
| Windows 10/11 (64-bit) | `FallenDupes-vX.Y.Z-Windows.zip`: one exe, no install needed |
| Mac with an Intel processor | `FallenDupes-vX.Y.Z-macOS-Intel.zip` |
| Mac with Apple Silicon (M1–M4) | `FallenDupes-vX.Y.Z-macOS-AppleSilicon.zip` |

**Windows:** the exe is not code-signed. If SmartScreen warns you, click **More info → Run anyway**.

### On a Mac: what to do

1. **Pick the right zip.** Apple menu → **About This Mac**: if it says **Chip: Apple M…**, take *AppleSilicon*; if it says **Processor: Intel…**, take *Intel*.
2. You need **macOS 12 (Monterey) or newer**.
3. Unzip it (double-click the zip) and drag **FallenDupes** to **Applications**.
4. **First start.** The app isn't notarized by Apple (that costs $99/year), so macOS blocks it the first time:
   - open FallenDupes once and close the message;
   - go to **System Settings → Privacy & Security**, scroll down to *"FallenDupes was blocked…"*, click **Open Anyway** and confirm with your password;
   - on macOS 12–14 you can instead right-click the app → **Open** → **Open**.

   You only do this once.
5. If macOS says the app **"is damaged and can't be opened"**, open **Terminal** (Applications → Utilities) and run once:
   ```
   xattr -cr /Applications/FallenDupes.app
   ```
   If it still doesn't start (Apple Silicon), also run:
   ```
   codesign --force --deep -s - /Applications/FallenDupes.app
   ```
6. **Folder access.** The first time you scan Desktop, Documents, Downloads or an external/network drive, macOS asks whether FallenDupes may read them: click **Allow**. If a folder shows up empty or you refused: **System Settings → Privacy & Security → Full Disk Access** → turn on FallenDupes.
7. The **Photos Library** is protected by macOS. For photos, export them to a normal folder first.
8. **Move to Trash** sends duplicates to the Mac's Trash, where you can get them back.

The app shows the same tips on its first start on a Mac:

![Mac welcome](screenshots/mac-welcome.png)

### Settings

- Windows: `%APPDATA%\FallenDupes\config.json`
- macOS: `~/.config/FallenDupes/config.json`

`log.txt` in the same folder lists every file that was moved.

---

## Română

![FallenDupes în română](screenshots/main-ro.png)

### Ce face

- **Un folder:** caută dubluri în el și în subfoldere (alegi câte niveluri).
- **Două foldere (A și B):** arată ce e în ambele, ce e doar în A și ce e doar în B. Util când verifici un backup sau un hard extern.
- Compară după **conținut**, nu după nume: o poză redenumită e găsită, două fișiere cu același nume dar conținut diferit nu sunt dubluri.
- Merge cu orice fel de fișiere: poze, muzică, documente, filme. La poze ai miniaturi și previzualizare.
- În fiecare grup păstrează automat un fișier (cel mai vechi; la două foldere, cel din A). Poți schimba regula sau bifa tu.
- **Adună ce păstrez:** copiază tot ce păstrezi într-un folder nou (de exemplu pe un hard mai mare), cu structura păstrată și fiecare copie verificată; nimic nu se suprascrie, originalele rămân neatinse, iar dacă se întrerupe o reiei de unde a rămas.
- **Unește folderele** (la două foldere): copiază în folderul de pe discul cu mai mult spațiu doar ce îi lipsește din celălalt, în aceleași subfoldere, ca cele două foldere să devină unul. Ce există deja acolo, chiar și sub alt nume, nu se mai copiază; celălalt folder rămâne neatins.
- **În Coș**, **Mută dublurile** (într-un folder, ca să le verifici înainte să le ștergi), **Raport CSV** pentru Excel.
- Nu șterge niciodată nimic definitiv. Pe NAS, stick sau card Windows nu are Coș, așa că aplicația nu te lasă să folosești Coșul acolo.

### Actualizări

Butonul **Actualizări** din dreapta sus caută pe GitHub o versiune nouă. Cu **Verifică automat** bifat, face asta la pornire și la câteva ore. Când apare o versiune nouă, butonul devine verde: un click arată noutățile, apoi **Actualizează acum**. Se descarcă, se verifică (SHA-256), aplicația se înlocuiește și repornește, iar setările rămân. Pe Mac, aplicația trebuie să fie într-un folder unde ai drept de scriere (Aplicații e în regulă). Versiunile mai vechi de 1.1.1 se înlocuiesc o dată de mână.

### Descărcare

Din [Releases](../../releases/latest) alege arhiva potrivită: **Windows**, **macOS-Intel** sau **macOS-AppleSilicon**.
Pe Windows, dacă apare SmartScreen: **Mai multe informații → Rulează oricum**.

### Pe Mac: ce ai de făcut

1. **Alege arhiva potrivită.** Meniul Apple → **Despre acest Mac**: dacă scrie **Cip: Apple M…**, ia *AppleSilicon*; dacă scrie **Procesor: Intel…**, ia *Intel*.
2. Ai nevoie de **macOS 12 (Monterey) sau mai nou**.
3. Dezarhivează (dublu-click pe zip) și trage **FallenDupes** în **Aplicații**.
4. **Prima pornire.** Aplicația nu e verificată de Apple (asta costă 99$/an), așa că macOS o blochează prima dată:
   - deschide FallenDupes o dată și închide mesajul;
   - mergi în **Setări sistem → Confidențialitate și securitate**, derulează la *„FallenDupes a fost blocat…”*, apasă **Deschide oricum** și confirmă cu parola;
   - pe macOS 12–14 merge și: click dreapta pe aplicație → **Deschide** → **Deschide**.

   Se face o singură dată.
5. Dacă macOS spune că aplicația **„e deteriorată și nu poate fi deschisă”**, deschide **Terminal** (Aplicații → Utilitare) și rulează o dată:
   ```
   xattr -cr /Applications/FallenDupes.app
   ```
   Dacă tot nu pornește (Apple Silicon), rulează și:
   ```
   codesign --force --deep -s - /Applications/FallenDupes.app
   ```
6. **Acces la foldere.** Prima dată când scanezi Desktop, Documente, Descărcări sau un disc extern/de rețea, macOS întreabă dacă FallenDupes are voie să le citească: apasă **Permite**. Dacă un folder apare gol sau ai refuzat: **Setări sistem → Confidențialitate și securitate → Acces complet la disc** → pornește FallenDupes.
7. **Biblioteca Fotografii** e protejată de macOS. Pentru poze, exportă-le întâi într-un folder obișnuit.
8. **În Coș** trimite dublurile în Coșul Mac-ului, de unde le poți recupera.

---

## Version history

- **1.1.1**: updates from inside the app (Updates button + Check automatically). New **Merge folders**: with two folders, copies into the one with more space only what it is missing from the other, into the same subfolders. Fixed: unticking the only kept file of a group left the box looking empty (the file was still kept). Now the other file is kept instead; to keep them all, tick them all.
- **1.1.0**: English interface (RO / EN toggle; the first time it follows the system language). On a Mac: a welcome message about permissions and an access tip when files are missing. Detailed Mac instructions in English and Romanian.
- **1.0.0**: first public release, for Windows and macOS (Intel and Apple Silicon).

## License

Free for personal, non-commercial use. All rights reserved, see [LICENSE](LICENSE).
