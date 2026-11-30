---
title: "Fountain house style - Blackadder transcription set"
author: salopst
pubDatetime: 2026-11-30T03:51:16Z
modDatetime: 2026-11-30T04:33:43Z
origin: github
description: "Style guide to be used in the review of the many Blackadder transcrptions cargo-culted over the years."
tags: ["markup", "British comedy", "sitcom", "transcription", "webdev"]
---


# Fountain house style - Blackadder transcription set

Set v1.2 - file rev 1.0 - 29 November 2026

Read this before touching any file in the set. It exists so that four episodes transcribed across several sessions stay one document with four parts rather than four dialects.

## 1. What these files are

Verbatim transcriptions of broadcast episodes, marked up as .fountain. Not adaptations, not shooting scripts. The words are the production's; only the markup and a defined list of corrections are ours.

The source files (*.md and *.txt) can be found at [https://github.com/salopst/blackadder-transcriptions](https://github.com/salopst/blackadder-transcriptions)

## 2. Encoding and punctuation

- ASCII only. No curly quotes, no non-breaking spaces, no en or em dash characters.
- Apostrophes and quotes are the straight characters.
- Dashes: a spaced hyphen, ` - `, for every parenthetical or interrupted dash. Never `--`, never an unspaced hyphen between words, never a dash character. Hyphens inside compound words stay unspaced.
- Ellipsis: three periods, `...`.
- British spelling throughout: -ise, -our, -re, theatre, defence, blackcurrant, marvellous, swaddling.

## 3. Capitalisation

- God, King, Queen, Majesty, Sire, Sir, Lord, Lady, Crown capitalised when they refer to the office or the deity, per period convention.
- `the King`, not `the king`, even mid-sentence. Same for `the Church`, `the Crown`, `the Court`.
- Factions and bodies capitalised as proper nouns: Roundheads, Lords, Clergy, Sodomites.
- Generic uses lower case: royalist, puritanism, bishop fellows.
- Keep the production's own oddities: `Doom`, `Cast in Order of Reverence`, `Edwin` for Edmund, `Enid`, `Egbert`, `Edna`.

## 4. Slugs

`.SCENE N - LOCATION - TIME`, forced with a leading period, numbered from 1 in broadcast order.

- Location first, then time. `KITCHEN, BLACKADDER HALL - 1648`, not `1648 - KITCHEN`.
- Nested places take a comma: `KING'S BEDCHAMBER, TOWER OF LONDON`.
- On-screen captions and cards that carry no dialogue are centred text: `>TWELVE MONTHS LATER.<`
- A caption that is narrated gets a cue, `CAPTION/NARRATION`, not a slug.
- No acts. These episodes have none; scenes are the only partition.

## 5. Elements

- Action in upper case, from the original bracketed cues, unbracketed.
- Delivery and gesture parentheticals in lower case on their own line under the cue: `(sarcastic)`, `(to a guard)`.
- Where a bracketed cue falls mid-speech, re-cue rather than break the block, or convert it to a parenthetical if it is short.
- Character cues upper case, no colon, extensions in parentheses: `(V.O.)` for narration, `(O.S.)` for off-screen voices.
- Lyrics use `~` per line.
- Simultaneous speakers take a combined cue: `BALDRICK AND PERCY`, `EVERYONE BUT RICHARD`.
- Overlapping lines are left sequential; the backslash markers in the sources are dropped.

## 6. Notes

Two kinds, and they are not interchangeable.

- `[[note]]` - attached in place, at the end of the line it concerns. Use for anything a reader might want to look up while reading: textual variants, uncertain words, explanation of a gag.
- `/* boneyard */` - block, above the first scene. Use for housekeeping that belongs to the file rather than a line: the transcription notes, the cast, the credits.

A note must not contain a blank line; continue it with `\` if it runs long.

## 7. Variants and uncertainty

- Never silently modernise a word you do not recognise. `metely`, `Grendel-stretchers?`, `pomphreys`, `coddlings`, `shilly-shallying` are the text.
- Maintain, but do not introduce, seeming archaic or older English: `captur'd`, `mete`, `prithee`, `thou`, `cometh` are examples.
- A variant note is numbered, dated, and says what the reading is, why, and whether anything was changed. It ends `No emendation.` unless it records a change.
- Unresolved words keep their source markers verbatim: `[?]`, `[????]`, `(??)`, `(???)`, `(??????????)`, `(tantuate?)`, `(Tabbis?)`.
- Where another transcription disagrees, note it and keep ours unless ours is demonstrably wrong.
- Silence is only for unambiguous slips: typos, doubled words, a misspelled proper noun, a garbled name that the credits settle.

## 8. Structure of a file

1. Header block: set name, file N of M, episode, set version, file rev, date, pointer to this guide.
2. Title page: Title, Credit/Author pairs, Draft date, Notes, Copyright.
3. `=` synopsis, one line.
4. Transcription notes boneyard.
5. Dramatis personae boneyard, with actor names.
6. The script.
7. Credits boneyard.
8. Any post-credits scene, as a numbered slug.

## 9. Things that break parsing

- A blank line inside a speech ends it and dumps the rest into action. Check every verse and every interrupted line.
- Two spaces on a blank line inside dialogue keeps it one block, if a visual gap is genuinely wanted.
- A boneyard at line 1 precedes the title page, which the spec wants first. Strict parsers drop the title page when they hit it. `Draft date` is duplicated in the title page as insurance. If this matters more than versioning, move the header below the title page.

## 10. Known upgrade path

`.SCENE N - ...` depends on a parser implementing forced headings; naive classifiers and Markdown pre-processors read it as action. The strictly more portable form is `INT.`/`EXT.` with the number as metadata: `INT. KITCHEN, BLACKADDER HALL - 1648 #1#`. Not yet adopted set-wide.