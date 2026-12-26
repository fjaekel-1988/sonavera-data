# Sonavera Data

Read-only lookup tables for the Sonavera music app, extracted from the MusicBrainz database dump, with additions from
Wikidata and the Discogs data dump.

## Source and licence

The data comes from the [MusicBrainz](https://musicbrainz.org) database dump (core data, released into the public
domain under [CC0](https://creativecommons.org/publicdomain/zero/1.0/)). MusicBrainz tags, genres and ratings (the
derived, non-commercial part of the dump) are not included.
Thank you to the MusicBrainz community for collecting this data.

Instruments and voice types of artists come from [Wikidata](https://www.wikidata.org) (CC0). Albums that MusicBrainz
does not list come from the monthly [Discogs data dump](https://data.discogs.com) (CC0); only the year, type and label
of each album are used, never the Discogs API. Track popularity comes from the
[ListenBrainz](https://listenbrainz.org) statistics dump (CC0): only totals per title and album, nothing about
individual users, and similar artists computed from it.

These tables are likewise released under CC0.

This applies to the .sdb files listed below; the .bin files are application data of Sonavera and are not covered.

## Format

Each release contains a `manifest.json` and several `.sdb` files. An `.sdb` file is a hash table of LZMA-compressed
buckets with a header of bucket offsets, so a client can fetch a single bucket with an HTTP range request instead of
downloading the whole file.

| File | Key → value |
|---|---|
| albums.sdb | artist + title → release groups |
| names.sdb | artist name → alternative names |
| artists.sdb | artist ID → Wikidata ID, type, years |
| people.sdb | artist name → matching artists |
| members.sdb | artist ID → band memberships |
| labels.sdb | label name → matching labels |
| groups.sdb | release group ID → type, label, date, Wikidata ID |
| credits.sdb | release group ID → credits per release |
| works.sdb | performer + composer → release groups with their works |
| aalbums.sdb | artist → all album titles (for tolerant matching) |
| ainstr.sdb | artist name → instruments, voice type, conductor (Wikidata), orchestra or choir (MusicBrainz) |
| similar.sdb | artist name → similar artists (names only, most similar first) |
| discogs.sdb | artist + title → albums missing from MusicBrainz: Discogs ID, year, type, label |
| rglisten.sdb | release group ID → number of listeners who have the album among their most played |
| popular.sdb | artist → titles with the number of listeners who have them among their most played |
