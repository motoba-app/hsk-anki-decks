# HSK Anki decks (New HSK 3.0)

Free Anki decks for the vocabulary of the new HSK 3.0, 2025 syllabus, levels 1 to 3.

- **Illustrations** for 622 of the 1,011 words, one simple drawing per meaning.
- **Mandarin audio** for every word and every example sentence.
- **An example sentence** per word, with pinyin and translation.
- **Pinyin and meanings** in 6 languages: English, French, Spanish, Portuguese, Japanese, Korean.

<p>
  <img src="docs/screenshots/hsk1-desktop.png" alt="The answer side of the HSK 1 card for 蛋糕 (cake) in Anki on a computer: pinyin, meaning, illustration and example sentence" width="560">
  <img src="docs/screenshots/hsk1-mobile.png" alt="The same card in AnkiMobile on an iPhone" width="259">
</p>

## The decks

| Level | Words & phrases | Illustrated words | Download | Word list | Customize |
| --- | --- | --- | --- | --- | --- |
| HSK 1 | 300 | 239 | [hsk1-v1.0.0](https://github.com/motoba-app/hsk-anki-decks/releases/tag/hsk1-v1.0.0) | [hsk1.csv](lists/hsk1.csv) | [Customize it on motoba.app](https://motoba.app/en/anki-decks/chinese/hsk-1?utm_source=github&utm_medium=referral&utm_campaign=hsk1-deck) |
| HSK 2 | 204 | 147 | [hsk2-v1.0.0](https://github.com/motoba-app/hsk-anki-decks/releases/tag/hsk2-v1.0.0) | [hsk2.csv](lists/hsk2.csv) | [Customize it on motoba.app](https://motoba.app/en/anki-decks/chinese/hsk-2?utm_source=github&utm_medium=referral&utm_campaign=hsk2-deck) |
| HSK 3 | 507 | 236 | [hsk3-v1.0.0](https://github.com/motoba-app/hsk-anki-decks/releases/tag/hsk3-v1.0.0) | [hsk3.csv](lists/hsk3.csv) | [Customize it on motoba.app](https://motoba.app/en/anki-decks/chinese/hsk-3?utm_source=github&utm_medium=referral&utm_campaign=hsk3-deck) |

HSK 2 and HSK 3 only hold the words that are new at their level, so start with HSK 1. Example sentences only use words from the same level or a lower one.

## What's on a card

Each word gives one card:

- **Front:** the word in simplified characters.
- **Back:** pinyin with tone marks, the meaning, the illustration when there is one, the word audio, then an example sentence with its pinyin, its translation and its audio. The word is in bold in the sentence.

New cards come in a learning order: words are grouped by theme, the most common first. Each note has a theme tag, such as `HSK1::food-drink`. The themes are actions, describing, everyday phrases, food & drink, grammar words, numbers & time, people & family, places & transport, and school & work.

## Languages

Meanings and sentence translations come in six languages, one file per language in each release:

| Language | File (HSK 1) |
| --- | --- |
| English | `hsk1-motoba.apkg` |
| French | `hsk1-motoba-fr.apkg` |
| Spanish | `hsk1-motoba-es.apkg` |
| Portuguese | `hsk1-motoba-pt.apkg` |
| Japanese | `hsk1-motoba-ja.apkg` |
| Korean | `hsk1-motoba-ko.apkg` |

HSK 2 and HSK 3 files follow the same pattern (`hsk2-motoba-fr.apkg`, and so on).

## Install

1. **Download** the `.apkg` file for your level and language from [Releases](https://github.com/motoba-app/hsk-anki-decks/releases), or from the deck's page on motoba.app.
2. **Import** it into Anki. On a computer, use File › Import and pick the file. On Android (AnkiDroid) or iPhone and iPad (AnkiMobile), open the file with the app.
3. **Study.** The deck shows up as "HSK 1 · New HSK 3.0" (or HSK 2, HSK 3).

The audio and the illustrations are inside the file, so the deck works offline and syncs through AnkiWeb like any other deck.

## Customize it

The files here are the default version. On the deck's page on motoba.app you can change it before you download it: pinyin on the front or hidden, traditional characters beside or instead of simplified, tone colours, listening and recall cards, and sentences, audio or illustrations turned off. The default deck needs no account; a custom version needs a free Motoba account.

- [Customize HSK 1 on motoba.app](https://motoba.app/en/anki-decks/chinese/hsk-1?utm_source=github&utm_medium=referral&utm_campaign=hsk1-deck)
- [Customize HSK 2 on motoba.app](https://motoba.app/en/anki-decks/chinese/hsk-2?utm_source=github&utm_medium=referral&utm_campaign=hsk2-deck)
- [Customize HSK 3 on motoba.app](https://motoba.app/en/anki-decks/chinese/hsk-3?utm_source=github&utm_medium=referral&utm_campaign=hsk3-deck)

## Updating

Every note keeps the same ID from one version to the next, in every variant of the deck. To update, download the new file and import it over the old deck. Your cards are updated in place and your review history is kept. The [changelog](CHANGELOG.md) lists what changed.

## Word lists

The [`lists/`](lists) folder has one CSV file per level, UTF-8, in the deck's order:

| Column | Content |
| --- | --- |
| `hanzi` | The word in simplified characters, as written in the syllabus |
| `traditional` | The word in traditional characters (same as `hanzi` when it is written the same way) |
| `pinyin` | Pinyin with tone marks |
| `meaning_en` | Meaning in English |
| `theme` | Theme of the word |
| `meaning_fr`, `meaning_es`, `meaning_pt`, `meaning_ja`, `meaning_ko` | Meaning in French, Spanish, Portuguese, Japanese and Korean |

A few words appear twice in a level when they have two readings or two meanings, for example 花 huā "flower" and 花 huā "to spend" in HSK 2.

## Corrections

If a pinyin, a meaning, a translation or a sentence is wrong, please [open a correction](https://github.com/motoba-app/hsk-anki-decks/issues/new?template=correction.yml). Give the level, the word, the field, what it says now, what it should say and, if you can, a source (a dictionary, a textbook, a native speaker). Fixes go into the next version and are listed in the changelog.

## License

- **Text and illustrations** (words, pinyin, meanings, example sentences, translations, word lists): [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). You can share and adapt them for non-commercial use, with credit to Motoba, under the same license.
- **Audio** (the MP3 files inside the decks): not under Creative Commons. You can use it to study with the deck, for yourself. Don't share it outside the deck, don't reuse it elsewhere, and don't use it to train, fine-tune or evaluate an AI model, or in a dataset.
- **The list of words** comes from the official HSK syllabus, which is public. No CC-CEDICT data is used.

Suggested credit: *HSK Anki decks by Motoba (https://motoba.app), CC BY-NC-SA 4.0.*

The full terms are in [LICENSE](LICENSE).

## Credits

- Word list: the official [New HSK 3.0 syllabus](https://hsk.cn-bj.ufileos.com/3.0/%E6%96%B0%E7%89%88HSK%E8%80%83%E8%AF%95%E5%A4%A7%E7%BA%B21219.pdf) (2025).
- Learning order: word frequencies from [jieba](https://github.com/fxsjy/jieba) (MIT).
- Meanings, example sentences and translations: Motoba.
- Audio: generated with ElevenLabs; every recording was checked by ear.
- Illustrations: Motoba (AI-assisted, Microsoft MAI-Image).
- Card font: [Instrument Sans](https://github.com/Instrument/instrument-sans), SIL Open Font License 1.1.

This project is not affiliated with the organisers of the HSK exam.
