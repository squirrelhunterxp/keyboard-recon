# Keyboard Recon · v1.2.2

**Learn to type with Drill Sergeant Chestnut, then hold the line against the Typos.**
Keyboard Recon is a free typing school and a Last Stand typing game that runs in your browser. It goes from home row to numbers and symbols, then into a story campaign from Fort Drum to the Thompson Park Vortex, dusk to dawn.

**It's not just for disabled players. Anyone can use it.** Kids learning to type for the first time, adults who never learned, fast typists who want to get faster, and people who type with one hand, a few fingers, a mouth stick or a prosthetic all play the same game and earn the same stars. Disabled Veteran Access is built in for anyone who needs it.

**▶ Play now: [keyboard-recon.netlify.app](https://keyboard-recon.netlify.app)** (free, nothing to install, a real keyboard is needed)

> Not medical advice. It's XP, not MD. The Typing Analyzer and Analyzer Test measure how someone types so the game can be set up to fit them. They are not a medical test.

Credits: **Squirrel Hunter XP** ([YouTube @SquirrelHunterXP](https://www.youtube.com/@SquirrelHunterXP)) · **Claude AI**

---

![Keyboard Recon main menu](docs/images/main-menu.png)

![Special Typing: Morse code school](docs/images/morse-code.png)

![Slate Check: the slate side of the paper](docs/images/slate-check.png)

## What's in it

| Part | What you get |
|---|---|
| **Lessons** | 21 lessons: home row first, then top row, bottom row, capitals, numbers, punctuation and symbols. The next key glows in its finger's color. A wrong key just waits. Nothing is ever "failed". |
| **Story Mode** | 7 levels, 5 units (Junior Squirrel to Special Forces). Type the word on a Typo to knock it down. Walkers and bikers come first ("on your left"). Each level ends in a speed duel. |
| **Regular Mode** | Just the lessons. No music, no talking, no story. |
| **Typing Test** | 3, 5, 10 minutes or open. Net WPM, accuracy and a printable certificate. |
| **More modes** | Endless · Cadence (letters fall down finger lanes to the beat) · Wackadoodles (gibberish, codes, passwords, lot numbers, the Clipboard drill) · Numpad 10-Key · Special Training. |
| **Disabled Veteran Access** | Hand Setup (all 10 fingers, pick your fingers, one hand centered, mirror mode, one finger or mouth stick, one-hand Dvorak), Keyboard Check, Key Swap, action keys on any key, controller button or switch, Sticky Shift, double-press filter, Auto pace, breaks, Big Screen. Every setup earns full stars. |
| **Typing Analyzer** | Runs quietly in every mode: double presses, held keys, neighbor-key hits, swapped letters, slow keys, hand drift. Results in Settings with a fix button on each finding. The **Analyzer Test** adds a guided test, including your controller, and a plain-words prompt you can give your own AI. |
| **Special Typing** (new in 1.2) | When the radios go down: **Morse code** taught the 1950s Army code school way (every letter at 20 WPM, only the gaps change), a speed ladder from 5 to 40 WPM with a secret 60, copy behind, sending with a key, Lights Out · the **POW tap code**, with the story and an honor page · **braille** Grade 1 and Grade 2 with a typing class (hand placement, dots under every letter) and six-key typing · **Slate Check** for the slate and stylus (flip to the mirrored slate side, check your punches, print both sides) · **hand letters** (ASL fingerspelling) with an optional on-device camera check · Army **hand-and-arm signals** from FM 21-60 · an Archive Room of the real manuals. |
| **Saves that survive** | Save code, a QR code to move it to another device, and a results file (.txt) you can keep and load later. A reminder tells you when it's time to back up. |
| **Works with DVIC** | Paste numbers from a [DVIC](https://github.com/squirrelhunterxp/DVIC) check-up into Keyboard Recon, or measure them with the Analyzer Test. |

## How to play

1. Open **[keyboard-recon.netlify.app](https://keyboard-recon.netlify.app)** in Chrome, Edge, Safari or Firefox.
2. Use a real keyboard. A phone or tablet needs a Bluetooth or USB keyboard.
3. Press any key or click once to turn on sound.
4. Pick **Story Mode** for the campaign, **Normal Typing** for the lessons and practice modes, or **Special Typing** for Morse, tap code, braille and hand letters.

Progress saves on your device. **More → Save Code** carries it to another device: copy the code, scan the QR, or save a results file (.txt).

**Run your own copy:** download this repository (green **Code** button → **Download ZIP**), unzip it, and put the folder on any web host (GitHub Pages, Netlify, your own server). To run it on your own PC, open a terminal in the folder and run `python -m http.server`, then go to `http://localhost:8000`. Opening `index.html` straight from the folder works, but browsers block the music and voices that way.

## Controls

| Do this | Keyboard | Controller |
|---|---|---|
| Fix a letter | Backspace | X |
| File a line or record | Enter | A |
| Shift (sticky) | Shift | LB |
| Flip (mirror mode) | Space (hold) | RB |
| Read the word again | F2 | Y |
| Hazelnut power-up | F4 (or type it) | B |
| Pause | Esc | START |
| Menus | arrows + Enter, mouse, touch | D-pad or stick, A select, B back |

Every action can be moved to any key, controller button or switch (Settings → Action Keys & Controllers). The normal keys keep working as backups.

## Manuals

- **[User Guide](docs/USER-GUIDE.md)**: the full manual.
- **[Quick Guide](docs/QUICK-GUIDE.md)**: one page to print and keep by the keyboard.
- Printable PDFs: [Overview](docs/Keyboard-Recon-Overview.pdf) · [Full Guide](docs/Keyboard-Recon-Full-Guide.pdf) · [Game box](docs/game-box/) (front, back, spine, and an 11x17 fold-up box to print).

## Screenshots

| | |
|---|---|
| ![The Last Stand](docs/images/last-stand.png) | ![Speed duel](docs/images/speed-duel.png) |
| **The Last Stand**: type the word on a Typo to knock it down | **Speed duel**: the big Typo types too. Beat it to the end of the line |
| ![A lesson](docs/images/lesson.png) | ![Hand Setup](docs/images/hand-setup.png) |
| **Lessons**: the next key glows in its finger's color | **Hand Setup**: tap a finger to set it ON, SHORT/SORE/PROSTHETIC or OFF |
| ![Typing Analyzer](docs/images/typing-analyzer.png) | ![Heat map](docs/images/heat-map.png) |
| **Typing Analyzer**: findings, each with a fix button | **Heat map**: green is clean, red is missed often |
| ![Cadence](docs/images/cadence.png) | ![Big Screen](docs/images/big-screen.png) |
| **Cadence**: letters fall down finger lanes to the beat | **Big Screen**: only what you need, in big letters |
| ![Analyzer Test](docs/images/analyzer-test.png) | ![Clipboard drill](docs/images/clipboard-drill.png) |
| **Analyzer Test**: one clear step at a time, HANDS OFF → READY → GO | **Clipboard drill**: hand receipt records, one wrong character and it's kicked back |
| ![Special Typing](docs/images/special-typing.png) | ![Tap code](docs/images/tap-code.png) |
| **Special Typing**: the old ways, when the radios go down | **Tap code**: row first, then column. Two knocks back: I hear you |
| ![Braille six-key](docs/images/braille.png) | ![Slate Check reading side](docs/images/slate-check-read.png) |
| **Braille**: F D S J K L are the six dots. Press them together | **Slate Check**: the same words on the reading side |
| ![Hand letters](docs/images/hand-letters.png) | ![Hand and arm signals](docs/images/hand-arm-signals.png) |
| **Hand letters**: your name, fingerspelled (left hand mirrors it) | **Hand-and-arm signals** from FM 21-60, moving |
| ![Honor page](docs/images/honor-page.png) | ![QR save](docs/images/qr-save.png) |
| **Honor page**: the men who made the tap code | **QR save**: scan it with your other device and paste what pops up |

The Typing Analyzer pictures use made-up sample numbers, not a real person's results.

## Folders

```
index.html             the whole game (one file)
audio/music/           music
audio/vo/              voices (audio/vo/sp: Special Typing)
asl/                   hand letter pictures (public domain, CC0)
lib/qrcode.js          QR maker (MIT)
lib/louis/             liblouis braille translator (LGPL), loaded only by Slate Check
docs/                  USER-GUIDE.md · QUICK-GUIDE.md · printable PDFs
docs/images/           screenshots
docs/game-box/         box art to print
manifest.webmanifest   install-to-home-screen settings, with the icons
```

## Status

**v1.2** adds Special Typing, the two-doors main menu, QR and results-file saves, and a backup reminder. **v1.1** was the first public release. Played by the creator on a Windows PC, and tested in Chrome with automated test players: every level is beaten on every unit, including by a slow one-handed typist at 6 words per minute, and random-tap tests (keyboard, touch and a simulated controller, at phone, tablet, PC and wide screen sizes) finish with no errors.
Not tested on real hardware yet: the Xbox Adaptive Controller, a half keyboard in mirror mode, one-hand Dvorak with the Windows layout turned on, the camera check with a real webcam, and scanning the QR with a real phone.

## For the VA, recreation therapists and veteran groups

Keyboard Recon was made by a retired Army veteran. It goes with [DVIC](https://github.com/squirrelhunterxp/DVIC) (Disabled Veterans Input Changer): DVIC fits the controller to the veteran, and Keyboard Recon fits the keyboard and the typing lessons.

- **Occupational and recreation therapists** can use Hand Setup to match a veteran's hands (missing or sore fingers, one hand, a prosthetic, a mouth stick) and let the lessons rebuild around them. Auto pace starts slow and never says "failed".
- **The Typing Analyzer** gives a plain-words picture of how someone types (double presses, held keys, hand drift, weak keys), with a log and a prompt for an AI to suggest settings. (Not a medical test. XP, not MD.)
- **Typing is a job skill.** The Typing Test prints a certificate with net WPM and accuracy, and the Numpad 10-Key and Clipboard drills practice data-entry work.
- **Free and open (MIT license).** Any VA facility, therapist, nonprofit, school or developer can use it, test it and improve it at no cost.

**If you work with veterans and want to try it, test it, or help it grow,** open an [Issue](../../issues) on this page, or reach Squirrel Hunter XP through [YouTube @SquirrelHunterXP](https://www.youtube.com/@SquirrelHunterXP).

## Privacy

Keyboard Recon runs entirely in your browser. Progress, settings and Typing Analyzer results are saved on your device only. Nothing you type is sent anywhere. Words are read aloud by your browser's own voice. The page loads its fonts from Google Fonts. The hand-letter **camera check is off until you turn it on**; the picture never leaves your device. The first time, it downloads Google's MediaPipe hand tracker.

## License

MIT — see [LICENSE](LICENSE). Free to use, change and share. Keep the credit line.

Third-party parts keep their own licenses: liblouis braille translator (LGPL 2.1 or later, `lib/louis/`), qrcode-generator by Kazuhiko Arase (MIT, `lib/qrcode.js`), ASL alphabet pictures from Wikimedia Commons (public domain, CC0, `asl/`), and MediaPipe Hands by Google (Apache 2.0, loaded from the web only when the camera check is turned on). The Army manuals in the Archive Room are U.S. government works.
