# Zoie Firkins' Personal Website

The source for my personal website at
[zmfirkins.github.io](https://zmfirkins.github.io/).

It is a static, desktop-inspired portfolio that introduces me and brings
together my projects, art, resume, interests, music, and contact information.
The repository also keeps an archived version of the site's earlier design.

## Site Features

- Draggable desktop-style windows
- Project and gallery detail views
- About, resume, library, music, and contact sections
- A library populated from a Google Sheets CSV
- A generated Letterboxd film feed
- Light and dark themes

## Built With

- HTML
- CSS
- Vanilla JavaScript
- Python
- GitHub Actions

## Repository Layout

- `index.html` - current website
- `css/` - desktop and theme styles
- `data/` - library and Letterboxd data
- `img/` - photos, artwork, icons, and other images
- `music/` - music files
- `projects/` - project images
- `scripts/` - JavaScript and site maintenance scripts
- `files/` - downloadable resume files
- `v1/` - archived version of the original website

## Running Locally

Open `index.html` directly in a browser, or serve the repository with a local
static server:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Maintaining the Letterboxd Feed

`scripts/update_letterboxd.py` fetches my latest rated films from Letterboxd and
writes them to `data/letterboxd.json`.

Run it manually with:

```powershell
python scripts/update_letterboxd.py
```

The `Update Letterboxd feed` workflow runs every six hours and commits changes
to `data/letterboxd.json` when the feed has been updated.

## Deploying to Neocities

The `Deploy to Neocities` workflow deploys the repository on pushes to `main`,
on manual runs, and after a successful Letterboxd feed update.

Add the Neocities API key as a GitHub Actions repository secret named
`NEOCITIES_API_TOKEN`. The key is available under Neocities account settings:
<https://neocities.org/settings/#api_key>

The deployment does not delete files that are present on Neocities but absent
from this repository.