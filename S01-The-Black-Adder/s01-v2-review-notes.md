# Season One Fountain v2: review notes

**Status: planning and reconciliation only.** No Season One Fountain file has been promoted to version 2. This note records the findings and decisions needed before that happens.

## Purpose

Version 2 should leave one dependable Season One record behind. The synopsis, cast reference, each Fountain title page, each Dramatis Personae boneyard, and the house guide should agree wherever they describe the same fact. Every disputed fact should remain visibly disputed until good evidence resolves it.

The house guide is now marked complete version 2. It is the style standard. It is not evidence that the current episode files have passed review.

## How to treat the sources

The episode recording is the primary source for what is spoken, shown, and performed. The end credits are primary for the credit wording actually shown. For scheduled dates and times, check the BBC Programme Index / BBC Genome and the underlying Radio Times listing. A listing establishes the published schedule; if there is evidence of a schedule change, confirm what aired from a transmission record, recording, or contemporary source.

Use the project synopsis and cast reference as useful editorial indexes, not as proof in themselves. Archived fan transcripts and general episode databases are leads. Check their claims against stronger sources. Record a source beside each consequential fact rather than citing a site once for an entire episode.

The single source of truth should be a Season One episode register, proposed as `series-01-episode-register.yaml`. It should record facts and their evidence once; the synopsis, cast reference, and Fountain headers/boneyards should then be reconciled to it. The register has not yet been created.

## Findings to carry forward

### Transmission order and dates

The Fountain filenames and catalogue episode numbers put *Born to Be King* at S01E02 and *The Queen of Spain's Beard* at S01E04. The Season One synopsis instead follows the reported original transmission order: *The Queen of Spain's Beard* second on 22 June 1983, then *Born to Be King* fourth on 6 July 1983. Blackadder Hall and British Comedy Guide report this swap, while common episode databases often show catalogue order and dates together. Check the BBC Programme Index / original Radio Times listing and look for evidence of a schedule change before treating the dates as settled.

The current Fountain notes have the dates on the opposite titles: S01E02 says 22 June; S01E04 says 6 July. The present files also use `Draft date:` for an air date. The v2 guide now says to use `Draft date:` only for the transcription's draft date and put the explicitly labelled original air date in `Notes:`. Correct the data and field meaning during the episode rollout; do not silently carry the current headers forward.

### Cast and Dramatis Personae

- The S01E02 Dramatis Personae uses role-first lines rather than the cue-key format used elsewhere. Its `The Laird of Roxburgh, Selkirk, and Peebles - Rowan Atkinson` entry needs to be reconciled with the actual on-screen role, script cue, and cast reference before canonicalizing it.
- The S01E04 Dramatis Personae includes `CAROLINE` without an actor, while the cast reference identifies Countess Caroline of Luxembourg as an uncredited Charlie Dean appearance. Other entries without performers need evidence or an explicit unresolved status.
- The S01E05 Dramatis Personae omits Harry. Its reviewed copy's transcription notes still say Woman 1/2 remain unresolved even though the file has Mrs. Tyler and Mrs. Field cues; at least one subsequent action line still calls the character WOMAN 1. Reconcile cue, action, boneyard, and cast reference together.
- The S01E06 Dramatis Personae equates Old Man and Retired Morris Dancer. The cast reference flags that role mapping for confirmation. Check the episode and document why the labels are aliases if retaining both.
- Do not map generic labels such as LORD 1/2, VILLAGER, or PEASANT 1/2 to named cast roles without episode evidence. A season cast table is not permission to guess a speaker.

### Episode 5 review copy and episode 6 synopsis

There are two S01E05 Fountain files. The `-reviewed` copy contains a long AI editorial review inside a boneyard, including old advice later corrected in that same note. Keep review notes in review documents, not in the screenplay. Decide which file is canonical, compare both against the archived source and recording, and retain one reviewed episode file before versioning.

The S01E06 Fountain synopsis says Edmund seeks six men; the Season One synopsis opening and Blackadder Hall say seven. TVmaze says six. Check the episode wording and distinguish a plot summary from an exact quotation; then harmonize the synopsis without overwriting a genuine difference in evidence.

## Pass criteria for Season One v2

- A reviewed episode register exists, with per-fact sources and explicit evidence status.
- Catalogue numbering, actual first-broadcast order, date, time, and channel are distinguished and supported.
- The synopsis and cast reference agree with the register or label unresolved differences.
- Each episode has one canonical Fountain file. Its title page, header boneyard, transcription notes, Dramatis Personae, scene cues, and credits agree with the register and the episode evidence.
- Fountain markup has been rendered and inspected; audio/credit/metadata checks are stated separately so markup review is not mistaken for transcription verification.
- Only then should the approved files receive the Season One v2 set/file version markers.

## Useful references

- [Complete house style version 2](../docs/fountain-style-guide.md)
- [Season One synopsis](series-01-synopsis-completed.md)
- [Season One cast reference](series-01-cast-completed.md)
- [BBC Programme Index / Genome](https://genome.ch.bbc.co.uk/)
- [Blackadder Hall episode guide](https://www.blackadderhall.com/series/the-black-adder.html) - useful secondary source; not a BBC record
- [British Comedy Guide, Born to Be King](https://www.comedy.co.uk/tv/blackadder/episodes/1/2/) - useful specialist secondary source; not a BBC record
