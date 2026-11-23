## 2026.10.25
- ~Wrong year fetched for overgeared - to check why~
> Expected logic:
> - if user has specified year manually with -—year or -y param, use it
> - if anime folder contains multiple seasons, find all seasons from animepahe and fetch the oldest and latest year from animepahe. If latest year has finished airing format should be like (2017-2026) else (2017-)
> - if it is just a single season folder, fetch year from animepahe
> - if no year found in animepahe, check jikan, mal etc.
> - if still no year found but anime title from animepahe (not user provided title or folder name) has an year use it. e.g. “Ranma ½ (2024)”
> - if folder name already contains a year, dont change it (unless —-update-years is passed)
> > - —-add-years adds years to folders that doesnt have year, defaults true
> > - —-update-years adds years to folders that doesnt have year, and update correct years to folders that already have year as well, defaults false
> > - —-year or -y to manually specify year, overrides both above params. only works for single anime download, not complete library scan.
> > - To remove —-year-tags, its redundant
> > > - my-idm needs to pass —-add-years or —-update-years based on config
> > > - existing older downloads for same anime should be in new folder when —update-years is used, and my-idm should show file not found for them, no need to handle it