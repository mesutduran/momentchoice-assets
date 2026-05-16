# MomentChoice Assets

Public asset CDN for the MomentChoice Android app. Served via
[jsDelivr](https://www.jsdelivr.com/) from this GitHub repo.

## URL pattern

```
https://cdn.jsdelivr.net/gh/<github_user>/momentchoice-assets@main/<path>
```

## Folder structure

```
characters/<charId>/{happy,sad,angry,neutral,surprised}.webp   — 768×768
scenes/<storyId>/<nodeId>.webp                                 — 16:9 atmosfer
posters/<storyId>.webp                                         — 3:4 kapak
```

## Workflow

1. AI generates PNG portraits + scenes + posters (flat naming)
2. `scripts/seed/convert_assets.js` converts to WebP + organizes into folders
3. Output dropped into this repo, `git push`
4. jsDelivr auto-caches the new files within minutes
5. Story import auto-wires URLs by convention — Firestore doesn't need re-import unless story metadata changes
