# Concordance: θεοσέβεια / θεοσεβής and εὐσέβεια / εὐσεβής families in the saved Greek texts

For entertainment, education, and research purposes only. Do your own research. If you don't have the capacity to operate in the legal and lawful yourself, then this may be a pointless endeavor with just a bot.

**Ties to the founder's Bible reason 1 (reverence, not fear).** Companion: `lawful-de-jure/studies/reverence-not-fear-eusebeia-theosebeia.md`.

## Sources and method
- **LXX:** `lawful-de-jure/saved/septuagint/swete-greek/swete-lxx-greek.txt` (Swete, polytonic accents). 60 headings: the 39 Hebrew-canon books in Greek plus the LXX additions, alternate recensions (Tobit Tbs; Daniel Theodotion Dat; Susanna Sut; Bel Bet), the Sirach prologue section (Sip), 1 Enoch (from the digital compilation, not in Swete's printed volumes), Psalms of Solomon and the Odes.
- **NT:** `lawful-de-jure/saved/greek-new-testament-tr/scrivener-1894-greek.txt` and `stephanus-1550-greek.txt`. Both files are **unaccented** (as in the source transcription), so the NT Greek forms below are shown as they appear, without accents. Stephanus and Scrivener agree on every hit (same 25 occurrences). Only one small non-target difference: 2 Peter 2:9 πειρασμῶν (Scrivener) vs πειρασμοῦ (Stephanus).
- **Search:** Python. Text normalized with Unicode NFD, combining marks dropped, lowercased, final sigma mapped to σ. Stems matched: `θεοσεβ` (covers θεοσέβεια, θεοσεβής and all cases), `ευσεβ` (covers εὐσέβεια, εὐσεβής, εὐσεβεῖν, εὐσεβῶς and all cases). No prefix before either stem was found (no compound like δυσ-ευσεβ). The opposite family `ασεβ` (ἀσέβεια etc.) is counted separately below and is not in the tables. Verse numbers were joined across wrapped lines in the NT files.
- **English:** NT gloss = KJV wording from `lawful-de-jure/saved/kjv-1611/king-james-bible-gutenberg-10.txt`. KJV Apocrypha (1 Esdras, Wisdom, Ecclesiasticus/Sirach, Judith, Baruch, Susanna, 2 Maccabees) = the saved Gutenberg #124 text. 3 Maccabees, 4 Maccabees and 1 Enoch are not in the KJV 1611; the 1 Enoch gloss uses Charles's 1917 translation (saved in `lawful-de-jure/saved/ethiopian-bible/`), and 3 and 4 Maccabees glosses are my own, labelled "(own gloss)". Brenton's English is not saved and was not used. No web lookups were needed; all books are present in the saved texts.

## Totals (word occurrences)
| Family | LXX (Swete) | NT (TR) |
|---|---|---|
| θεοσεβ- (theosebeia / theosebes) | **13** | **2** |
| ευσεβ- (eusebeia / eusebes / eusebein / eusebōs) | **103** | **23** |
| Opposite ἀσεβ- (asebeia family), separate count | 349 | 16 |

LXX θεοσεβ- forms: θεοσέβεια 4, θεοσέβειά 1, θεοσεβής 5, θεοσεβεῖς 1, θεοσεβίας 1, θεοσεβοῦς 1 = 13. LXX ευσεβ- forms include εὐσέβεια/εὐσεβείας/εὐσέβειαν, εὐσεβής/εὐσεβοῦς/εὐσεβεῖ/εὐσεβῶν/εὐσεβέσιν/εὐσεβεῖς, εὐσεβοῦμεν, εὐσεβοῦντας, εὐσεβούντων, εὐσεβεῖτε, εὐσεβήσουσι, εὐσεβῶς. NT θεοσεβ-: θεοσεβης (John 9:31), θεοσεβειαν (1 Tim 2:10).

## Old Testament and Apocrypha (LXX, Swete)

| Book | Ch:Vs | Greek form | Gloss |
|---|---|---|---|
| Genesis | 20:11 | θεοσέβεια | "Surely there is no reverence for God in this place" (KJV: "Surely the fear of God is not in this place") |
| Exodus | 18:21 | θεοσεβεῖς | able men, "God-revering" (KJV: "such as fear God") |
| 1 Esdras | 1:21 (KJV 1:23) | εὐσεβείας | Josias's works upright "with a heart full of godliness" (KJV 1611 Apocrypha, 1:23: "with an heart full of godliness") |
| Proverbs | 1:7 | εὐσέβεια | "εὐσέβεια toward God is the beginning of understanding" (KJV 1:7a: "The fear of the LORD is the beginning of knowledge"; the LXX has εὐσέβεια in the second clause) |
| Proverbs | 12:12 | εὐσεβῶν | "the roots of the εὐσεβῶν are in strongholds" (KJV: "the root of the righteous yieldeth fruit") |
| Proverbs | 13:11 | εὐσεβείας | he who gathers "with εὐσεβείας" shall be increased (KJV: "he that gathereth by labour shall increase") |
| Proverbs | 13:19 | εὐσεβῶν | "the desires of the εὐσεβῶν delight the soul" (KJV: "The desire accomplished is sweet to the soul") |
| Ecclesiastes | 3:16 | εὐσεβής | in the place of the righteous, "there was the εὐσεβής" (KJV: "the place of righteousness, that iniquity was there") |
| Job | 1:1 | θεοσεβής | Job was true, blameless, just, "God-revering", abstaining from every evil thing (KJV: "one that feared God") |
| Job | 1:8 | θεοσεβής | same description (KJV: "one that feareth God") |
| Job | 2:3 | θεοσεβής | same description (KJV: "one that feareth God") |
| Job | 28:28 | θεοσέβειά | "Behold, θεοσέβειά is wisdom" (KJV: "Behold, the fear of the LORD, that is wisdom") |
| Wisdom of Solomon | 10:12 | εὐσέβεια | "that he might know that εὐσέβεια is stronger than all" (KJV 1611 Apocrypha: "that goodness is stronger than all") |
| Ecclesiasticus (Sirach) | 1:25 | θεοσέβεια | "θεοσέβεια is an abomination to a sinner" (KJV 1611 Apocrypha: "godliness is an abomination to a sinner") |
| Ecclesiasticus (Sirach) | 11:17 | εὐσεβέσιν | the gift of the Lord remains with the εὐσεβέσιν (KJV Apocrypha: "with the godly") |
| Ecclesiasticus (Sirach) | 11:22 | εὐσεβοῦς | the blessing of the Lord is in the reward of the εὐσεβοῦς (KJV Apocrypha: "of the godly") |
| Ecclesiasticus (Sirach) | 12:2 | εὐσεβεῖ | "Do good to the εὐσεβεῖ" (KJV Apocrypha: "Do good to the godly man") |
| Ecclesiasticus (Sirach) | 12:4 | εὐσεβεῖ | "Give to the εὐσεβεῖ, and help not a sinner" (KJV Apocrypha: "Give to the godly man") |
| Ecclesiasticus (Sirach) | 13:17 | εὐσεβῆ | "so the sinner with the εὐσεβῆ" (KJV Apocrypha: "so the sinner with the godly") |
| Ecclesiasticus (Sirach) | 13:24 | εὐσεβοῦς | poverty is evil "in the mouths of the εὐσεβοῦς" (KJV Apocrypha: "in the mouth of the ungodly" — wording differs) |
| Ecclesiasticus (Sirach) | 16:13 | εὐσεβοῦς | the patience of the εὐσεβοῦς shall not be delayed (KJV Apocrypha: "the patience of the godly") |
| Ecclesiasticus (Sirach) | 23:12 | εὐσεβῶν | all such things shall be far from the εὐσεβῶν (KJV Apocrypha: "far from the godly") |
| Ecclesiasticus (Sirach) | 27:11 | εὐσεβοῦς | the discourse of the εὐσεβοῦς is always wisdom (KJV Apocrypha: "a godly man") |
| Ecclesiasticus (Sirach) | 27:29 | εὐσεβῶν | those who rejoice at the fall of the εὐσεβῶν shall be caught in a snare (KJV Apocrypha: "the fall of the righteous") |
| Ecclesiasticus (Sirach) | 28:22 | εὐσεβῶν | it shall not have rule over the εὐσεβῶν (KJV Apocrypha: "them that fear God") |
| Ecclesiasticus (Sirach) | 36:14 (KJV 33:14) | εὐσεβοῦς | good set against evil, so "the sinner against the εὐσεβοῦς" (KJV Apocrypha 33:14: "so is the godly against the sinner") |
| Ecclesiasticus (Sirach) | 37:12 | εὐσεβοῦς | "be continually with a εὐσεβοῦς man" (KJV Apocrypha: "with a godly man") |
| Ecclesiasticus (Sirach) | 39:27 | εὐσεβέσιν | all these things are for good to the εὐσεβέσιν (KJV Apocrypha: "to the godly") |
| Ecclesiasticus (Sirach) | 43:33 | εὐσεβέσιν | to the εὐσεβέσιν he gave wisdom (KJV Apocrypha: "to the godly hath he given wisdom") |
| Ecclesiasticus (Sirach) | 49:3 | εὐσέβειαν | in the days of the lawless he strengthened τὴν εὐσέβειαν (KJV Apocrypha: "he established the worship of God") |
| Judith | 8:31 | εὐσεβὴς | "because thou art a εὐσεβὴς woman" (KJV Apocrypha: "because thou art a godly woman") |
| Judith | 11:17 | θεοσεβής | "thy servant is θεοσεβής, and serves the God of heaven night and day" (KJV Apocrypha: "thy servant is religious") |
| Micah | 7:2 | εὐσεβὴς | "the εὐσεβὴς is perished from the earth" (KJV: "The good man is perished out of the earth") |
| Isaiah | 11:2 | εὐσεβείας | the spirit of knowledge and of εὐσεβείας (KJV: "the spirit of knowledge and of the fear of the LORD") |
| Isaiah | 24:16 | εὐσεβεῖ | "Hope for the εὐσεβεῖ" (KJV: "even glory to the righteous"; wording differs) |
| Isaiah | 26:7 | εὐσεβῶν (×2) | "the way of the εὐσεβῶν became straight" (KJV: "The way of the just is uprightness") |
| Isaiah | 32:8 | εὐσεβεῖς | "the εὐσεβεῖς counselled wise things" (KJV: "But the liberal deviseth liberal things") |
| Isaiah | 33:6 | εὐσέβεια | wisdom and knowledge and εὐσέβεια come to the Lord (KJV: "the fear of the LORD is his treasure") |
| Baruch | 5:4 | θεοσεβίας | "The peace of righteousness, and the glory of θεοσεβίας" (KJV Apocrypha: "The glory of God's worship") |
| Susanna (Old Greek) | 1:60, appendix [2] (Theodotion/KJV ending 1:62–64) | εὐσεβήσουσι | appended saying: "for the young will be εὐσεβήσουσι (reverent), and there shall be in them a spirit of knowledge and understanding" (own gloss; not in the KJV ending, which ends with Daniel's reputation, 1:64) |
| 2 Maccabees | 1:19 | εὐσεβεῖς | "the εὐσεβεῖς priests" hid the fire (KJV Apocrypha: "the priests that were then devout") |
| 2 Maccabees | 3:1 | εὐσέβειάν | the laws kept well "because of the εὐσέβειάν of Onias" (KJV Apocrypha: "because of the godliness of Onias") |
| 2 Maccabees | 12:45 | εὐσεβίας, εὐσεβὴς | those "fallen asleep with εὐσεβίας"; "holy and εὐσεβὴς the thought" (KJV Apocrypha: "those that died godly… an holy and good thought") |
| 3 Maccabees | 1:9 | εὐσεβείᾳ | the king "struck by the earnestness and εὐσεβείᾳ" of the place (own gloss; not in KJV 1611) |
| 3 Maccabees | 2:31 | εὐσεβείας | some lightly hated "the steps of the city's εὐσεβείας" (own gloss) |
| 3 Maccabees | 2:32 | εὐσεβείας | the majority "did not depart from the εὐσεβείας" (own gloss) |
| 4 Maccabees | 1:1 | εὐσεβὴς | whether "the εὐσεβὴς reason" is master of the passions (own gloss; 4 Maccabees is not in KJV 1611) |
| 4 Maccabees | 1:7 | εὐσεβὴς | same theme (own gloss) |
| 4 Maccabees | 5:18 | εὐσεβείᾳ | to annul "the glory of εὐσεβείᾳ" (own gloss) |
| 4 Maccabees | 5:24 | εὐσέβειαν | the law teaches εὐσέβειαν, "to revere only the one true God" (own gloss) |
| 4 Maccabees | 5:31 | εὐσέβειαν | old age does not stop the reason from being young "for the sake of εὐσέβειαν" (own gloss) |
| 4 Maccabees | 5:38 | εὐσεβείας | "over my reasonings about εὐσεβείας you will not be master" (own gloss) |
| 4 Maccabees | 6:2 | εὐσέβειαν | the old man adorned with "the dignity of εὐσέβειαν" (own gloss) |
| 4 Maccabees | 6:22 | εὐσεβείας | "die nobly for the sake of εὐσεβείας" (own gloss) |
| 4 Maccabees | 6:31 | εὐσεβὴς | "the εὐσεβὴς reason is master of the passions" (own gloss) |
| 4 Maccabees | 7:1 | εὐσεβείας | steering "the ship of εὐσεβείας" (own gloss) |
| 4 Maccabees | 7:3 | εὐσεβείας | "did not turn the rudders of εὐσεβείας" (own gloss) |
| 4 Maccabees | 7:4 | εὐσεβείας | "the reason that shields εὐσεβείας" (own gloss) |
| 4 Maccabees | 7:6 | θεοσέβειαν | did not defile the belly that held θεοσέβειαν (own gloss) |
| 4 Maccabees | 7:16 | εὐσέβειαν, εὐσεβὴς | despised torments "because of εὐσέβειαν"; "the εὐσεβὴς reason" (own gloss) |
| 4 Maccabees | 7:18 | εὐσεβείας | those who care for εὐσεβείας with the whole heart (own gloss) |
| 4 Maccabees | 7:21 | εὐσεβῶς | whoever "εὐσεβῶς philosophizes" (own gloss) |
| 4 Maccabees | 7:22 | εὐσέβειαν | master the passions "because of εὐσέβειαν" (own gloss) |
| 4 Maccabees | 7:24 | εὐσεβείας | youths philosophizing with "the reason of εὐσεβείας" (own gloss) |
| 4 Maccabees | 9:6 | εὐσέβειαν | the old died "because of εὐσέβειαν" (own gloss) |
| 4 Maccabees | 9:7 | εὐσέβειαν | if you kill our souls "because of εὐσέβειαν" (own gloss) |
| 4 Maccabees | 9:23 | εὐσεβείας | a holy campaign "for εὐσεβείας" (own gloss) |
| 4 Maccabees | 9:29 | εὐσέβειαν | sweet is every death "for our ancestral εὐσέβειαν" (own gloss) |
| 4 Maccabees | 9:30 | εὐσέβειαν | the endurance "because of our εὐσέβειαν" (own gloss) |
| 4 Maccabees | 10:15 | εὐσεβῶν | "the renowned life of the εὐσεβῶν" (own gloss) |
| 4 Maccabees | 11:5 | εὐσεβοῦμεν | "that we εὐσεβοῦμεν the Creator of all" (own gloss) |
| 4 Maccabees | 11:8 | εὐσεβοῦντας | you war against "those who εὐσεβοῦντας toward God" (own gloss) |
| 4 Maccabees | 11:20 | εὐσέβειαν | brothers called to a training in pains "because of εὐσέβειαν" (own gloss) |
| 4 Maccabees | 11:21 | εὐσεβὴς | "unconquerable is the εὐσεβὴς knowledge" (own gloss) |
| 4 Maccabees | 11:23 | εὐσεβούντων | enemy of "those who truly εὐσεβούντων" (own gloss) |
| 4 Maccabees | 12:11 | εὐσεβείας | "the athletes of εὐσεβείας" (own gloss) |
| 4 Maccabees | 12:14 | εὐσέβειαν | they fulfilled "the εὐσέβειαν toward God" (own gloss) |
| 4 Maccabees | 13:1 | εὐσεβὴς | "the εὐσεβὴς reason" master of the passions (own gloss) |
| 4 Maccabees | 13:7 | εὐσεβείας | fortified "the harbour of εὐσεβείας" (own gloss) |
| 4 Maccabees | 13:8 | εὐσεβείας | "a holy chorus of εὐσεβείας" (own gloss) |
| 4 Maccabees | 13:10 | εὐσεβίας | not be cowardly toward "the demonstration of εὐσεβίας" (own gloss; spelling εὐσεβίας without the ε) |
| 4 Maccabees | 13:12 | εὐσέβειαν | Isaac submitted to be slain "because of εὐσέβειαν" (own gloss) |
| 4 Maccabees | 13:26 | εὐσεβείᾳ | "with εὐσεβείᾳ" brotherly love made more desired (own gloss) |
| 4 Maccabees | 13:27 | εὐσέβειαν | endured seeing brothers tortured "because of εὐσέβειαν" (own gloss) |
| 4 Maccabees | 14:3 | εὐσεβείας | the harmony of the seven brothers "about εὐσεβείας" (own gloss) |
| 4 Maccabees | 14:6 | εὐσεβείας | moved as by "an immortal soul of εὐσεβείας" (own gloss) |
| 4 Maccabees | 14:7 | εὐσέβειαν | seven days of creation "about εὐσέβειαν" (own gloss) |
| 4 Maccabees | 15:1 | εὐσέβεια | "εὐσέβεια dearer to a mother than her children" (own gloss) |
| 4 Maccabees | 15:2 | εὐσεβείας | two choices, "εὐσεβείας" and the sons' safety (own gloss) |
| 4 Maccabees | 15:3 | εὐσέβειαν | she loved εὐσέβειαν more (own gloss) |
| 4 Maccabees | 15:12 | εὐσεβείας | urged them to "the death of εὐσεβείας" (own gloss) |
| 4 Maccabees | 15:14 | εὐσέβειαν | she did not change "because of εὐσέβειαν" (own gloss) |
| 4 Maccabees | 15:17 | εὐσέβειαν | "you alone brought forth εὐσέβειαν whole" (own gloss) |
| 4 Maccabees | 15:23 | εὐσεβὴς | "the εὐσεβὴς reason" made her brave (own gloss) |
| 4 Maccabees | 15:28 | θεοσεβοῦς | she remembered the endurance "of θεοσεβοῦς Abraham" (own gloss) |
| 4 Maccabees | 15:29 | εὐσεβείας | "defender of εὐσεβείας" (own gloss) |
| 4 Maccabees | 15:32 | εὐσεβείας | endured "the storms of εὐσεβείας" (own gloss) |
| 4 Maccabees | 16:1 | εὐσεβὴς | "the εὐσεβὴς reason" master of the passions (own gloss) |
| 4 Maccabees | 16:4 | εὐσεβείας | with "the reason of εὐσεβείας" she quenched passions (own gloss) |
| 4 Maccabees | 16:11 | θεοσεβὴς | "the holy and θεοσεβὴς mother" (own gloss) |
| 4 Maccabees | 16:13 | εὐσεβείας | urged them toward death "for the sake of εὐσεβείας" (own gloss) |
| 4 Maccabees | 16:14 | εὐσέβειαν | "O mother, soldier of God through εὐσέβειαν" (own gloss) |
| 4 Maccabees | 16:17 | εὐσέβειαν | the old man endures pains "for εὐσέβειαν" (own gloss) |
| 4 Maccabees | 16:23 | εὐσέβειαν | knowing εὐσέβειαν, not to resist pains would be unreasonable (own gloss) |
| 4 Maccabees | 17:5 | εὐσέβειαν | guiding her seven sons "toward εὐσέβειαν" (own gloss) |
| 4 Maccabees | 17:7 | εὐσέβειαν (×2) | to paint "the εὐσέβειαν of your story"; mother of seven enduring tortures "for εὐσέβειαν" (own gloss) |
| 4 Maccabees | 17:15 | θεοσέβεια | "θεοσέβεια was victorious, crowning her athletes" (own gloss) |
| 4 Maccabees | 17:22 | εὐσεβῶν | through the blood "of those εὐσεβῶν" (own gloss) |
| 4 Maccabees | 18:1 | εὐσεβεῖτε | "obey this law, and εὐσεβεῖτε in every way" (own gloss) |
| 4 Maccabees | 18:2 | εὐσεβὴς | "the εὐσεβὴς reason" master of the passions (own gloss) |
| 4 Maccabees | 18:3 | εὐσέβειαν | they gave their bodies to pains "because of εὐσέβειαν" (own gloss) |
| 1 Enoch (Greek; digital compilation, not in Swete's printed volumes) | 27:3 | εὐσεβεῖς | "here shall the εὐσεβεῖς bless the Lord of Glory" (Charles 1917, Greek-based text: "here shall the godly bless the Lord of Glory"; his Ethiopic-based text has "the merciful") |

**LXX row count:** 112 verse-rows; 13 θεοσεβ- occurrences and 103 ευσεβ- occurrences (Isaiah 26:7, 2 Maccabees 12:45, 4 Maccabees 7:16 and 17:7 each carry two).

## New Testament (TR: Scrivener 1894 and Stephanus 1550, identical here)

| Book | Ch:Vs | Greek form (unaccented in file) | Gloss (KJV) |
|---|---|---|---|
| John | 9:31 | θεοσεβης | "if any man be a worshipper of God, and doeth his will, him he heareth" |
| Acts | 3:12 | ευσεβεια | "as though by our own power or holiness we had made this man to walk" |
| Acts | 10:2 | ευσεβης | "A devout man, and one that feared God with all his house" |
| Acts | 10:7 | ευσεβη | "a devout soldier" |
| Acts | 17:23 | ευσεβειτε | "Whom therefore ye ignorantly worship, him declare I unto you" |
| Acts | 22:12 | ευσεβης | "a devout man according to the law" |
| 1 Timothy | 2:2 | ευσεβεια | "in all godliness and honesty" |
| 1 Timothy | 2:10 | θεοσεβειαν | "women professing godliness" |
| 1 Timothy | 3:16 | ευσεβειας | "great is the mystery of godliness" |
| 1 Timothy | 4:7 | ευσεβειαν | "exercise thyself rather unto godliness" |
| 1 Timothy | 4:8 | ευσεβεια | "godliness is profitable unto all things" |
| 1 Timothy | 5:4 | ευσεβειν | "let them learn first to shew piety at home" |
| 1 Timothy | 6:3 | ευσεβειαν | "the doctrine which is according to godliness" |
| 1 Timothy | 6:5 | ευσεβειαν | "supposing that gain is godliness" |
| 1 Timothy | 6:6 | ευσεβεια | "godliness with contentment is great gain" |
| 1 Timothy | 6:11 | ευσεβειαν | "follow after righteousness, godliness, faith, love" |
| 2 Timothy | 3:5 | ευσεβειας | "Having a form of godliness, but denying the power thereof" |
| 2 Timothy | 3:12 | ευσεβως | "all that will live godly in Christ Jesus" |
| Titus | 1:1 | ευσεβειαν | "the truth which is after godliness" |
| Titus | 2:12 | ευσεβως | "live soberly, righteously, and godly" (same verse also has ἀσέβειαν, "ungodliness") |
| 2 Peter | 1:3 | ευσεβειαν | "all things that pertain unto life and godliness" |
| 2 Peter | 1:6 | ευσεβειαν | "to patience godliness" |
| 2 Peter | 1:7 | ευσεβεια | "And to godliness brotherly kindness" |
| 2 Peter | 2:9 | ευσεβεις | "The Lord knoweth how to deliver the godly out of temptations" |
| 2 Peter | 3:11 | ευσεβειαις | "in all holy conversation and godliness" |

**NT totals:** θεοσεβ- 2; ευσεβ- 23.

## Where both families appear near each other (same verse or within about 3 verses)
1. **4 Maccabees 7:3–7:6.** εὐσεβείας in 7:3 and 7:4; θεοσέβειαν in 7:6.
2. **4 Maccabees 15:28–15:29.** θεοσεβοῦς in 15:28 ("θεοσεβοῦς Abraham"); εὐσεβείας in 15:29.
3. **4 Maccabees 16:11–16:14.** θεοσεβὴς in 16:11 ("the holy and θεοσεβὴς mother"); εὐσεβείας in 16:13 and εὐσέβειαν in 16:14.

No verse has both families in the same verse. Outside 4 Maccabees, no passage within 3 verses has both. The nearest NT pair is 1 Timothy 2:2 (ευσεβεια) and 2:10 (θεοσεβειαν), 8 verses apart, so it is not counted. The LXX Old Greek Susanna hit and the Judith 8:31 / 11:17 pair are far apart.

## Caveats
- NT files are unaccented; accents in the NT table are not restored.
- Versification: 1 Esdras LXX 1:21 = KJV Apocrypha 1:23; Ecclesiasticus LXX 36:14 = KJV Apocrypha 33:14 (chapters 30–36 are ordered differently); Susanna Old Greek ends at 1:60 with an appended saying ([1]–[2]) that is not in the Theodotion/KJV ending (1:62–64).
- Some LXX passages differ in content from the KJV (e.g. Proverbs 12:12, 13:11; Isaiah 24:16, 32:8; Ecclesiastes 3:16). The glosses describe the Greek.
- 3 Maccabees, 4 Maccabees and 1 Enoch are not in the KJV 1611.
- The opposite family ἀσεβ- (349 LXX, 16 NT occurrences, including a few odd spellings such as ασεβηβιαν) was excluded from the tables. δυσσεβ- (impious) in 1 Esdras, 2 and 3 Maccabees is also a separate word and not counted.
