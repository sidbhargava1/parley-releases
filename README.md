# Parley releases

Parley teaches you a language by swapping a few words into your AI assistant's replies. This repo holds the Mac app (under Releases) and `appcast.xml`, the feed installed copies check every hour.

## Install

For macOS 14 or later on Apple silicon, with Python 3.9 or later.

1. [Download the newest version](https://github.com/sidbhargava1/parley-releases/releases/latest/download/Parley.dmg), open it, and drag Parley onto Applications.
2. Open Parley. It isn't notarized by Apple, so macOS blocks the first launch. Dismiss the warning, then choose **Open Anyway** in System Settings, under Privacy & Security.
3. Press **Connect** in Parley, then start a new Claude Code session. Your first word arrives with it.

For GitHub Copilot CLI, run this in Terminal instead of pressing Connect:

    python3 /Applications/Parley.app/Contents/Resources/parley/parley.py install copilot

## Updates

With Copilot CLI, run the install line again after an update, because Copilot keeps its own copy of the instructions. Claude Code needs nothing.

The menu says when a new version is ready. Each one carries a signature that the installed app checks first. The check sends nothing about you or your words.

## Credits

Updates use [Sparkle](https://sparkle-project.org). Its licence is inside the app. Japanese words were checked against [JMdict](https://www.edrdg.org/jmdict/j_jmdict.html) and [KANJIDIC](https://www.edrdg.org/wiki/index.php/KANJIDIC_Project), property of the Electronic Dictionary Research and Development Group, used under its [licence](https://www.edrdg.org/edrdg/licence.html), through [jmdict-simplified](https://github.com/scriptin/jmdict-simplified). Words in the other languages were checked against [Wiktionary](https://en.wiktionary.org). The word recordings were made with [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) (Apache 2.0). Its French voice was trained on the [SIWIS](https://datashare.ed.ac.uk/handle/10283/2353) recordings (CC BY 4.0).
