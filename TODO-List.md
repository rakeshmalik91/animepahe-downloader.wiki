## 2026.10.25
1. Wrong year fetched for overgeared - to check why

Expected logic:
- if user has specified year manually with -—year or -y param, use it (ensure —-year or -y param only works for single anime download, not complete library scan)
- if anime folder contains multiple seasons, find all seasons from animepahe and fetch the oldest year from animepahe
- if it is just a single season folder, fetch year from animepahe
- if no year found in animepahe, check jikan, mal etc.
- if still no year found but anime title from animepahe (not user provided title or folder name) has an year use it
- if folder name already contains a year, dont change it (unless —-update-year=true is passed, introduce this new param)