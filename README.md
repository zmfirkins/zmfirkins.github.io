# zmfirkins.github.io

## Deploying to Neocities

The `Deploy to Neocities` GitHub Actions workflow deploys the site on pushes to
`main` and after a successful Letterboxd feed update. To enable it, add your
Neocities API key as a repository Actions secret named `NEOCITIES_API_TOKEN`.
You can find the key in your Neocities account settings:
https://neocities.org/settings/#api_key

The workflow does not delete remote files that are absent from this repository.