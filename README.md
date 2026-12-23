<a id="top"></a>

![CyberCAT-SimpleGUI Afterglow — Cyberpunk 2077 for Windows](assets/cover.svg)

<h1 align="center">CyberCAT-SimpleGUI Afterglow</h1>

<p align="center">
  <strong>Compare two versions of V before choosing what to keep.</strong>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#walkthrough">Walkthrough</a> ·
  <a href="#windows">Windows</a> ·
  <a href="#recipes">Recipes</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="release_note.md">Release notes</a>
</p>

> [!NOTE]
> **Unofficial project · v1.1.0 “Split Timeline”**  
> Installer and portable packages for Windows 10 and 11.
> The sample data below comes from the bundled example files.

## Why Afterglow?

You tried a new inventory setup on a copy of a familiar save. The stash looks right, but V also gained attribute points. A side-by-side review makes that extra change visible before you commit.

**CyberCAT-SimpleGUI Afterglow** is an independent Windows fork of [Deweh/CyberCAT-SimpleGUI](https://github.com/Deweh/CyberCAT-SimpleGUI).
The original project edits Cyberpunk 2077 saves, including inventory, character attributes and appearance.

The Afterglow edition builds its workflow around **Timeline branches**, **Field review** and **Intent filter**.

| Project detail | Selection |
| --- | --- |
| Target | Windows 10 and 11 · x64 |
| Edition | Afterglow |
| Release | [v1.1.0 · Split Timeline](release_note.md) |
| Formats | Installer EXE · Portable ZIP |
| Source license | [MIT (editor source)](https://github.com/Deweh/CyberCAT-SimpleGUI/blob/master/LICENSE) |

<a id="highlights"></a>

## What the fork adds

![Timeline branches · Field review · Intent filter](assets/guide.svg)

### 01 · Timeline branches

**Create named working copies from one untouched baseline.**

Give each branch a short purpose such as Stash tidy or Wardrobe test.

> Keep the baseline outside the game’s active save directory.

### 02 · Field review

**Group changes by inventory, character and quest data.**

Expand a group to inspect the original and proposed values side by side.

> An unfamiliar field stays in the review queue until you resolve it.

### 03 · Intent filter

**Choose which categories belong in the current edit.**

Flag changes outside those categories before writing a working copy.

> Reopen the result and compare it with the baseline once more.

---

<a id="walkthrough"></a>

## Walkthrough

### Stash tidy branch

The values and names in this example come from the bundled sample.

| Field | Baseline | Working copy | Review |
| --- | --- | --- | --- |
| Backpack kits | 14 | 9 | Five kits left the bag. |
| Stash kits | 3 | 8 | The same five arrived here. |
| Attribute points | 2 | 3 | Revert the unrelated edit. |
| Quest flags | 0 changes | 0 changes | Keep this group closed. |

**What to check first**

Reopen the written copy and compare it again before testing it in game.

**Where the example stops**

Unknown modded records may have relationships the field view cannot display.

### Try the sample

Open [stash-review.csv](assets/stash-review.csv) in a spreadsheet or text editor.
This UTF-8 file contains two example records.

```csv
field,baseline,working,action
inventory.kits,14,9,keep
player.attribute_points,2,3,revert
```

---

<a id="windows"></a>

## Windows packages

**Built for Windows x64.** Download the asset that matches your setup.

| Package | Asset |
| --- | --- |
| Installer | `CyberCAT-SimpleGUI-Afterglow-1.1.0-win-x64-setup.exe` |
| Portable | `CyberCAT-SimpleGUI-Afterglow-1.1.0-win-x64-portable.zip` |

SHA-256 checksums for both assets are listed in `SHA256SUMS.txt`.

### Before your first session

- **Required** · Two copies of a supported Cyberpunk 2077 save from the same playthrough.
- **Preparation** · Close the game, let cloud sync finish and back up the complete slot outside the saves directory.
- **First check** · Check the playtime, game patch and character in the source summary.

### Installer edition

Choose this for a regular setup on one PC.

1. Select the setup EXE for the version you intend to use.
2. Check the publisher and release source before opening the installer.
3. Choose the installation folder and follow the setup prompts.
4. Open **CyberCAT-SimpleGUI Afterglow** from the Start menu.
5. Review the first-session checklist above.

### Portable edition

Choose this for a self-contained copy of the application folder.

1. Select the portable ZIP for the same release.
2. Extract the entire archive into a writable folder.
3. Keep the bundled resources alongside `CyberCAT-SimpleGUI-Afterglow.exe`.
4. Open the application from the extracted directory.
5. Keep its local `Data` folder when moving the copy.

> [!TIP]
> Portable mode covers the application and its local preferences.
> External prerequisites and the files you work with remain separate.

### Where preferences belong

| Edition | Location |
| --- | --- |
| Installed | `%LOCALAPPDATA%\CyberCAT-SimpleGUI-Afterglow\` |
| Portable | `.\Data\` |
| Exported reports | A folder you choose when saving |

---

<a id="recipes"></a>

## Session recipes

### Move a stack

1. Open a duplicate of the slot and name the branch Stash tidy.
2. Move five kits from the backpack to the stash.
3. Check that the combined count is still seventeen.

### Review a character edit

1. Choose Inventory as the only intended category.
2. Expand the unexpected attribute change and restore its original value.
3. Recalculate the comparison before writing a new copy.

### Validate the branch

1. Reopen the edited copy and check the slot metadata.
2. Confirm that the inventory delta matches your notes.
3. Test a separate slot in game and keep the backup until it loads correctly.

### Keyboard shortcuts

| Shortcut | In the active workspace |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>1</kbd> | Branch the working copy |
| <kbd>Ctrl</kbd> + <kbd>2</kbd> | Review changed fields |
| <kbd>Ctrl</kbd> + <kbd>3</kbd> | Show unintended edits |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>E</kbd> | Export the current review |
| <kbd>Esc</kbd> | Dismiss the open preview |

These shortcuts work in the Windows interface.
They apply when the workspace has focus and the cursor is outside a text field.

## Troubleshooting

### All fields differ

The two slots may belong to different characters.

**Next step** · Match the baseline by timestamp and playthrough.

### A modded item is unknown

The editor may lack its definition.

**Next step** · Keep the record unchanged and check the original mod list.

### The slot is read-only

The save format may be newer than supported.

**Next step** · Use a supported editor version before attempting any changes.

<a id="faq"></a>

## Frequently asked questions

<details>
<summary><strong>Can I merge two playthroughs?</strong></summary>

The comparison assumes a shared baseline. Quest state across different characters is outside its scope.

</details>

<details>
<summary><strong>Does a clean diff guarantee a working save?</strong></summary>

No. Cross-field relationships and mod-specific data may still affect loading. Test the copy in game.

</details>

<details>
<summary><strong>Why keep the full slot folder?</strong></summary>

A slot can contain metadata and a preview alongside sav.dat. Keeping them together makes the original easier to restore.

</details>

<details>
<summary><strong>Where can I find the original project?</strong></summary>

Visit [Deweh/CyberCAT-SimpleGUI](https://github.com/Deweh/CyberCAT-SimpleGUI).
The original authors maintain their own project and release schedule.

</details>

---

## Release checklist

The first Windows release is **Split Timeline**.
The following checks cover the release.

- [x] Check the playtime, game patch and character in the source summary.
- [x] Reopen the written copy and compare it again before testing it in game.
- [x] Compare the exported columns with [the example file](assets/stash-review.csv).
- [x] Check the installer on a clean Windows x64 profile.
- [x] Verify that the portable copy finds its preferences after a folder move.

### Beyond v1.1.0

Compare a third working copy against the original branch point without merging saves.

## Feedback

Use the fork’s own issue tracker for edition-specific feedback.
Keep the report small enough for someone else to reproduce.

**Include these details**

Game patch, affected category and a minimal before-and-after example without a personal save.

**Add the environment**

- Windows version and architecture
- CyberCAT-SimpleGUI Afterglow version and package type
- Steps leading up to the discrepancy
- Expected result and observed result

Review attachments for account names, personal paths and unrelated data before sharing.

## Credits and licensing

The starting point for this fork is [Deweh/CyberCAT-SimpleGUI](https://github.com/Deweh/CyberCAT-SimpleGUI).
Credit belongs to Deweh and the upstream contributors for the original work.

**Upstream license** · [MIT (editor source)](https://github.com/Deweh/CyberCAT-SimpleGUI/blob/master/LICENSE)

The upstream distribution with WolvenKit and the Kraken decompressor is covered by GPL v3.0. For the same bundle, include the matching source, WolvenKit submodule revision, patch and [third-party notices](https://github.com/Deweh/CyberCAT-SimpleGUI/blob/master/THIRD-PARTY-NOTICES.md).

CyberCAT-SimpleGUI Afterglow is an independent fork.
Its name and sample data do not imply endorsement by the upstream team.

---

<p align="center">
  <a href="#top">Back to top ↑</a> ·
  <a href="release_note.md">Release notes</a> ·
  <a href="https://github.com/Deweh/CyberCAT-SimpleGUI">Original project ↗</a>
</p>
