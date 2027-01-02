# Install guide

*Ten minutes of you. Half an hour of your PC. One glass of anything.*

## Before you start

| You need | |
|---|---|
| **Windows** | 10 or 11, 64-bit |
| **Processor** | One with AVX2: Intel 4th generation, AMD Ryzen, or newer |
| **Card** | NVIDIA RTX. RTX 50 for 3x and more frame generation. Under 7 GB, or without Resizable BAR, Martini plays with its Classic engine by itself |
| **Memory** | 16 GB or more is the comfortable place |
| **Space** | About 8 GB free where Martini lives, for the first start. An SSD, please |
| **The game** | Your own copy. Martini does not include it and cannot get it for you |

## Install it

1. **Download** `Martini-8.2.0-win64.zip` and `SHA256SUMS.txt` from this repository's **Releases**. Nowhere else.
2. **Check it** (a good habit). Open PowerShell beside the file:
   ```powershell
   Get-FileHash .\Martini-8.2.0-win64.zip -Algorithm SHA256
   ```
   The long number has to match the one in `SHA256SUMS.txt`.
3. **Unzip it** into a new, empty folder with a short name, such as `D:\Martini`. Not in the game's folder, and not over an older copy.
4. **Open `Martini.exe`.** Windows may say it does not know the program: it is not signed by a paid certificate. If the number in step 2 matched, press *More info → Run anyway*.
5. **Choose the folder** of your copy of the game.
6. **System → Runtimes → Install recommended.** This gets the DLSS, frame generation and DLSS 5 files that suit your card, and checks each one.
7. **Home → Your card.** Press your glass: 4, 6, 8 or 12 GB.
8. Press **Play**.

> [!NOTE]
> **The first start is slow, once.** Martini prepares the graphics from your own copy of the game: from ten minutes to about half an hour. Leave it. The next starts skip this.

## Add the Crew (Sexier Jason, Sexier Lucia)

**From 8.2.0 they are inside.** Mods → **The Crew**, one switch. By hand, if you like it better:

1. Close the game.
2. Unzip `Crew-Mods-8.2.0.zip` into the `mods` folder beside `Martini.exe`. Make the folder if it is not there.
3. They need **ViceHook**, the loader most mods use. Get it from its author's page.
4. Open **Mods** in Martini and switch on the ones you want.

What each one does is in the [mods guide](MODS.md).

## Update

**From 8.0.0 or 8.1.0:** open Martini, press **Check for updates**, then **Update**. It is signed, it is checked, and the old one comes back if the new one will not open. Your mods, settings and saves stay.

**From an older one:** close the game and Martini, unzip the new version into its **own** folder, and point it at the same game. Your saves are not in Martini's folder, so they stay. Keep the old folder until you like the new one.

## Remove

Delete Martini's folder. Saves are kept apart in your Windows user data, and Martini does not touch your game's files.

## If something is wrong

| What you see | What to do |
|---|---|
| **The first start takes forever** | Let it finish once. Close browsers if memory is short |
| **It stutters after some minutes** | Your card is full. Press **Clear VRAM**, then choose the smaller glass |
| **The streets build late** | The drive is busy or slow. Pause downloads and disk encryption, and use an SSD |
| **DLSS 5 is missing** | System → Runtimes → Install recommended, then Recheck all |
| **It crashed** | Open Martini again. It offers a safer setup, or to turn off the mod it suspects |
| **Worse than before** | Home → **Way back** returns to the engine you had |
| **It works, but I miss my settings** | Every one-press change has **Undo** |
| **Still stuck** | Performance → **Send a report** saves one ZIP without your name or folders. Attach it to an issue |
