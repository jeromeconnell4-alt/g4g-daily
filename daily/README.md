# Daily files

Each morning the roundup saves three files here and pushes them:

- `offers.json` – the full, current list of deals for the Offers page (JSON array)
- `roundup.pdf` – the day's roundup PDF
- `manifest.json` – `{"date": "YYYY-MM-DD", "offers_sha256": "...", "count": N, "pdf": "roundup.pdf", "captions": ["...", ...]}`

The push starts the "Site sync" job, which asks gambleforgains.com to check for the new day.
The website applies the update only if every safety check passes, then emails the roundup to the team.

`current.json` is written by the Site sync job: it is a copy of the deals list that is live on the website right now.
The morning roundup starts from it.
