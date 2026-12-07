# Swete, The Old Testament in Greek (Septuagint) — Lawful side

Henry Barclay Swete, *The Old Testament in Greek according to the Septuagint*, Cambridge University Press. The printed volumes are the 1909–1930 issues of the 1887–1894 edition (Vol. I, 4th ed. 1909; Vol. II, 3rd ed. 1907; Vol. III, 4th ed. 1912, reprinted 1930). The Greek is public domain.

This is the Greek Old Testament (LXX) saved as plain UTF-8 text, no English. (The KJV is the only English Bible text kept as a base translation in this wiki.)

## Source and license

- Printed edition: public domain. Scans: [Vol. I](https://archive.org/details/theoldtestamenti00unknuoft), [Vol. II](https://archive.org/details/oldtestamenting02swet), [Vol. III](https://archive.org/details/oldtestgreek00unknuoft).
- Digital word list and versification: Pasquale Amicarelli, published by Eliran Wong / BibleBento.com as [LXX-Swete-1930](https://github.com/eliranwong/LXX-Swete-1930) (GNU GPL v3.0). See `LICENSE-GPL-3.0.txt` and `UPSTREAM-README.md`.
- This reading text was rebuilt on 2026-12-07 from that word list (`01-Swete_word_with_punctuations.csv`) and versification (`00-Swete_versification.csv`), so each verse keeps all of its words. A widely copied plain-text dump of the same compilation dropped the first word of every verse and was not used.

Rahlfs 1935 and Rahlfs-Hanhart are copyrighted (Deutsche Bibelgesellschaft) and are not saved here. Use them only as links, for example [CCAT / Rahlfs morphology](https://ccat.sas.upenn.edu/gopher/text/religion/biblical/lxxmorph/).

Brenton's 1851 English translation was not saved (the founder: the KJV is the only English). A public-domain Brenton Greek text is at [eBible.org grcbrent](https://ebible.org/pdf/grcbrent/) if it is wanted later.

## File list and sizes

- `swete-lxx-greek.txt` — 7,670,115 bytes (7.3 MB), UTF-8 Greek Unicode, 30,533 verses in 60 headings
- `LICENSE-GPL-3.0.txt` — the GPL-3.0 text that covers the digital compilation
- `UPSTREAM-README.md` — upstream readme
- this README

## Books present

The 39 books of the Hebrew canon, in Greek, plus the usual LXX books (1 Esdras, Wisdom, Sirach, Judith, Tobit, Baruch, the Epistle of Jeremiah, the additions to Esther and Daniel, 1–4 Maccabees, the Psalms of Solomon, and the Biblical Odes). Some books appear in two recensions in this compilation (Tobit and Tbs; Daniel and Dat / Theodotion; Susanna and Sut; Bel and Bet). Sirach has a short Sip section as well as the main Sirach text.

**1 Enoch (1En, 353 verses)** is in this digital compilation, in Greek. It is not in Swete's three printed volumes, which end with 4 Maccabees, the Psalms of Solomon, and the Odes. It is kept here because it was in the source compilation; treat it as a bonus Greek Enoch text, not as a page of the 1909–1930 books.

Book headings and verse counts are listed at the top of each section in `swete-lxx-greek.txt` as `===== Name (code) =====`.

## Sample (Genesis 1:1–3)

```
1:1 ΕΝ ΑΡΧΗ ἐποίησεν ὁ θεὸς τὸν οὐρανὸν καὶ τὴν γῆν.
1:2 ἡ δὲ γῆ ἦν ἀόρατος καὶ ἀκατασκεύαστος, καὶ σκότος ἐπάνω τῆς ἀβύσσου· καὶ πνεῦμα θεοῦ ἐπεφέρετο ἐπάνω τοῦ ὕδατος.
1:3 καὶ εἶπεν ὁ θεός Γενηθήτω φῶς· καὶ ἐγένετο φῶς.
```

Spot-checked: the Greek is real Unicode (including polytonic accents and breathings), not mojibake; Genesis 1:1 has the opening words ΕΝ ΑΡΧΗ; Psalm 1:1 begins ΜΑΚΑΡΙΟΣ ἀνὴρ; no U+FFFD replacement characters.
