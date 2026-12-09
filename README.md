# brucefarrow.com

A static website served from the repository root on Azure Static Web Apps. There is no build step.

## Pages

- `index.html`: "voidX744 Magazine", a page of videos from one YouTube channel. It loads `videos.json` and falls back to the channel's YouTube feed if that file is missing or empty.
- `11plus.html`: "11+ Practice Quiz" for Colchester Royal Grammar School, with links to the past papers and mark schemes in `11plus/`.
- `maths-practice-nov30.html` and `maths-practice-nov30-answers.html`: a maths practice sheet for Sunday 30th November and its mark scheme.
- `11plus/`: PDF past papers, mark schemes and a maths practice sheet.

## Video list

`.github/workflows/update-videos.yml` refreshes `videos.json` from the channel's YouTube feed. It runs every three hours (cron `17 */3 * * *`), on manual dispatch, and when the workflow or its script changes. The script is `.github/scripts/update_videos.py`.

- If the feed can't be fetched or parsed, the existing `videos.json` is left alone, so the site keeps the last good list.
- If `videos.json` changed, the workflow commits it and redeploys the site.
- New videos get a short blurb written by Claude when the optional `ANTHROPIC_API_KEY` repository secret is set. Without it they have no blurb.

## Deployment

`.github/workflows/azure-static-web-apps-gray-sand-0b9cd0210.yml` deploys on every push to `main` and builds a preview for each pull request. It needs the `AZURE_STATIC_WEB_APPS_API_TOKEN_GRAY_SAND_0B9CD0210` repository secret. Both workflows share one concurrency group, so two production deploys never overlap.

## Local preview

The page fetches `videos.json`, so serve the folder instead of opening `index.html` directly. Any static file server works, for example:

```
python -m http.server 8000
```

Then open `http://localhost:8000/`.

## TODO

- TODO(Paul): say who the site is for and where the brucefarrow.com domain is pointed. Neither is recorded in the repository.
