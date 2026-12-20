# Sonavera Data

Read-only lookup tables for the Sonavera music app, extracted from the MusicBrainz database dump.

## Source and licence

The data comes from the [MusicBrainz](https://musicbrainz.org) database dump (core data, released into the public
domain under [CC0](https://creativecommons.org/publicdomain/zero/1.0/)). MusicBrainz tags and genres are not included.
Thank you to the MusicBrainz community for collecting this data.

These tables are likewise released under CC0.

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
| groups.sdb | release group ID → type, label, date, rating, Wikidata ID |
| credits.sdb | release group ID → credits per release |
| works.sdb | performer + composer → release groups with their works |
