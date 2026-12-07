# Hebrew Masoretic text (Leningrad Codex / UXLC) — Lawful side

The complete Hebrew Bible (Tanakh, 39 books), in Hebrew with vowels and accents, no English. The Torah / Chumash books in this set are Genesis, Exodus, Leviticus, Numbers and Deuteronomy — the same five books a printed Chumash contains. This is the public-domain Hebrew of those books, plus the rest of the Tanakh.

## What this text is, and the name

The files are the **Unicode/XML Leningrad Codex (UXLC) 2.6**, build 27.7, 18 October 2026, from [tanach.us](https://tanach.us/). UXLC is a transcription of the Leningrad Codex (the basis of the *Biblia Hebraica* and of the Masoretic text used today). It is a public fork of the Westminster Leningrad Codex, WLC 4.20 (25 January 2016, Groves Center).

tanach.us asks that the UXLC not be labeled as the WLC itself, because they have made further corrections toward the Leningrad Codex since the 2016 WLC snapshot. The folder name `hebrew-masoretic-wlc` marks the WLC/Leningrad family of texts; the files themselves are UXLC, as their headers say.

The Masoretic Hebrew (Ben Chayyim 1524–25 was the printed edition behind the KJV Old Testament) and the Leningrad Codex (1008 AD) belong to the same Masoretic tradition. They are not the same printed edition, but this is the standard public-domain digital Masoretic text.

## Source and license

- Download: [Tanach.txt.zip](https://tanach.us/TextFiles/Tanach.txt.zip) (layout: Full; content: Accents), from [tanach.us Technical](https://tanach.us/Pages/Technical.html) and [Text files](https://tanach.us/Pages/TextFiles.html).
- License (see `License.html`): "All biblical Hebrew text, in any format, may be viewed or copied without restriction." Citation appreciated: Unicode/XML Leningrad Codex, UXLC 2.6 (27.7), Tanach.us Inc., West Redding, CT, USA, October 2026.
- The Open Scriptures morphhb project also has the WLC, but its morphology layer is CC BY 4.0; only the unrestricted tanach.us Hebrew text is saved here.
- Saved 2026-12-07.

## File list and sizes

39 book files, plus a header, an index and the license. Total text: 6,067,334 bytes (about 5.8 MB), UTF-8.

The five Torah / Chumash books: `Genesis.txt`, `Exodus.txt`, `Leviticus.txt`, `Numbers.txt`, `Deuteronomy.txt`.

The other 34: `Joshua.txt`, `Judges.txt`, `Samuel_1.txt`, `Samuel_2.txt`, `Kings_1.txt`, `Kings_2.txt`, `Isaiah.txt`, `Jeremiah.txt`, `Ezekiel.txt`, `Hosea.txt`, `Joel.txt`, `Amos.txt`, `Obadiah.txt`, `Jonah.txt`, `Micah.txt`, `Nahum.txt`, `Habakkuk.txt`, `Zephaniah.txt`, `Haggai.txt`, `Zechariah.txt`, `Malachi.txt`, `Psalms.txt`, `Proverbs.txt`, `Job.txt`, `Song_of_Songs.txt`, `Ruth.txt`, `Lamentations.txt`, `Ecclesiastes.txt`, `Esther.txt`, `Daniel.txt`, `Ezra.txt`, `Nehemiah.txt`, `Chronicles_1.txt`, `Chronicles_2.txt`.

Also: `TanachHeader.txt`, `TanachIndex.txt`, `License.html`.

Each book file uses the tanach.us text layout (a short UXLC header, then one verse per line, with bidi marks). Hebrew consonants, nikkud (vowels) and cantillation marks are present.

## Sample (Genesis 1:1–3)

```
בְּרֵאשִׁ֖ית בָּרָ֣א אֱלֹהִ֑ים אֵ֥ת הַשָּׁמַ֖יִם וְאֵ֥ת הָאָֽרֶץ׃
וְהָאָ֗רֶץ הָיְתָ֥ה תֹ֙הוּ֙ וָבֹ֔הוּ וְחֹ֖שֶׁךְ עַל־פְּנֵ֣י תְה֑וֹם וְר֣וּחַ אֱלֹהִ֔ים מְרַחֶ֖פֶת עַל־פְּנֵ֥י הַמָּֽיִם׃
וַיֹּ֥אמֶר אֱלֹהִ֖ים יְהִ֣י א֑וֹר וַֽיְהִי־אֽוֹר׃
```

Spot-checked: the Hebrew is real Unicode in the Hebrew block, with nikkud, not mojibake, and no U+FFFD replacement characters. All 39 books are present.
