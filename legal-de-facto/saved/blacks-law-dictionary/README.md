# Black's Law Dictionary (Legal side)

For entertainment, education, and research purposes only. Do your own research. If you don't have the capacity to operate in the legal and lawful yourself, then this may be a pointless endeavor with just a bot.

Legal (de facto) side only (rules 15, 20 and 24).

| Edition | Year | In this public version |
|---|---|---|
| 1st (*A Dictionary of Law*) | 1891 | Full text, `blacks-law-1st-1891.txt` (public domain; OCR with some misread characters) |
| 2nd | 1910 | Full text, `blacks-law-2nd-1910.txt` (public domain; text layer) |
| 3rd | 1933 | Link stub only: `blacks-law-3rd-1933.md` (copyrighted) |
| Revised 4th | 1968 | Link stub only: `blacks-law-4th-rev-1968.md` (copyrighted) |
| 5th | 1979 | Link stub only: `blacks-law-5th-1979.md` (copyrighted) |
| 6th | 1990 | Link stub only: `blacks-law-6th-1990.md` (copyrighted) |

Note: the 1st-edition scan ends at "OYEZ" (page 871), so the P-Z part, including "PERSON", is missing from that file. The 1st edition is OCR text; check the original scan when wording matters.

Where to get the originals: the 1st and 2nd editions are scanned on archive.org and linked from https://onestupidfuck.com/state-citizen-resources. If you own or can legally obtain a later edition, drop your own text or PDF into this folder.

## How to look up a term
```
cd legal-de-facto/saved/blacks-law-dictionary
grep -n -A 20 '^ *PERSON\.' blacks-law-2nd-1910.txt    # headword in caps
grep -l -i 'natural person' *.txt                       # which editions mention it
```
Text is two-column, so a definition may interleave with the next column; read a few lines around the hit.
