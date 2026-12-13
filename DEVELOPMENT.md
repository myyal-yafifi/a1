# Adamaworlds Game: progress and development guide

## The story so far

The game is a browser boss-battle game. It works with keyboard, controller and touch (including iPad), in English, Dutch and Arabic. Music and sound are generated in code with Web Audio, so there are no audio files.

| Dates (2026) | What happened |
| --- | --- |
| Nov 29–30 | First version, iPad support, touch joystick, version number on the title screen, win conversation |
| Dec 1 | Chapters menu, chapter 2 with Pompai and Wolly, green soul, translations, saved language |
| Dec 2 | Chapter 2 art, attacks and shop; chapter 3 (Taxar's vault, cage, bank soul) |
| Dec 3–4 | Chapter 4 (Hanak, Mitch, pink soul, new music), own red soul attacks for chapters 3 and 4 |
| Dec 5 | Chapter 5 (Nix, the Spirit's Core) |
| Dec 11 | Chapter 6 (Twisty vs Discuss, blue soul), pause menu, Extras with playarounds |
| Dec 12 | Balance changes, debug team builder, new Mitch super |

### Chapter unlocks

Each win gives a soul, and most souls open the next chapter.

| Chapter | Needs | Reward |
| --- | --- | --- |
| 1 | nothing | dark soul (opens the Chapters menu) |
| 2 | Chapters menu | grave soul |
| 3 | grave soul | bank soul |
| 4 | bank soul | pastry soul |
| 5 | pastry soul | darker soul |
| 6 | darker soul | junk soul |

## How the project is laid out

| Path | Contents |
| --- | --- |
| `school/1mainschool.html` | The whole game: HTML, CSS and about 8,700 lines of JavaScript |
| `school/*.png` | Sprites, loaded by file name from the HTML |
| `school/sprite-originals/` | Earlier versions of sprites |
| `.githooks/pre-commit` | Raises the version number on each commit |
| `school/1mainschool.html.orig` | An old copy of the game. Do not edit it; it can probably be deleted |

There is no build step, package file or automated test.

## Dev cycle

1. **Set up (once per computer):** `git config core.hooksPath .githooks`
2. **Edit** `school/1mainschool.html`, or add PNGs to `school/`.
3. **Run:** open the HTML file in a browser and reload after each change. Keep the browser console open (F12); missing images are reported there.
4. **Test:** use the debug menu to jump to the part you changed.
5. **Commit and push:** the hook updates `VERSION` on the title screen.
6. **Check the live copy:** the version number shows whether your change is there. How the game is hosted is not recorded in this repo, so add that here.

### Debug menu

Open it during a battle:

- Keyboard: press **F** and **G** together.
- Controller: hold **triangle** for 2 seconds.

It sets the round, boss HP, party HP, MS and buffs, and has a team builder.

### Saved progress

Souls, language, controls and volume are saved in the browser's `localStorage`, under keys starting with `nix`. To test as a new player, use the title screen's new file button or a private window.

## Extending the game

Search for the names below in `1mainschool.html`. Line numbers move too often to list.

### Add an attack

- Chapter 1: the `enemyAttacks` list, spawned by `spawnAttackWave`.
- Chapters with their own red soul attacks: `ownAttacks[chapter]`, spawned by `spawnOwnWave`.
- Chapter 2 knives: `threadAttacks`, spawned by `spawnKnifeWave`.
- Chapter 6 dirt: `dirtAttacks`, spawned by `spawnDirtWave`.

Add the name and description in **all three languages** and an entry in `intervals` at the same position. Then add the behaviour to the spawn function, and drawing code if it is a new kind of object.

### Add a sprite

Put the PNG in `school/`, load it with `loadImage("name.png")`, and draw it in the matching `draw...` function. Friends that glow or change in the dark also need `-dark.png` or `-body.png` copies (see `darkImages` and `skelyBodyImages`).

### Add a chapter

Use the chapter 6 commit (`git show a5fdde2`) as a worked example. It covers:

1. A button in the `chapter-list` HTML.
2. `showChapterN` and `pressChapterN`, wired up like chapter 6.
3. `openChapter`, and the saved "return to chapter" value near the end of the script.
4. The required soul, and an award function for the new reward.
5. Story, ending and item text in three languages.
6. Party, boss, sprites and background.
7. Attacks and a song (`updateSong` picks which one plays).

## Traps

- **Chapter 6 is `chapter === 2` with `testMatch = true`.** Any `chapter === 2` check also applies to chapter 6 unless it excludes `testMatch`.
- **Song function names do not match chapter numbers.** `playChapterThreeStep` plays in chapter 2, `playChapterTwoStep` in chapter 3, and `playChapterSixStep` in chapter 6.
- **Text comes in three languages.** Arabic is right to left, so check its layout too.
- **Leaving a battle reloads the page.** Anything that must survive has to be saved first.

## Ideas for making work easier

- Split the single file into separate scripts (data, music, drawing, battle).
- Record where the game is hosted and how it is updated.
- Give chapter 6 its own chapter number instead of the `testMatch` flag.
