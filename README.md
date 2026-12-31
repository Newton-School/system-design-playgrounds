# system-design-playgrounds

Interactive system design playgrounds, built to embed in the Newton School platform as
**client-evaluated** game questions (Newton Game Integration Contract v1.3).

Hosted on GitHub Pages: https://newton-school.github.io/system-design-playgrounds/

## Playgrounds

| Playground | URL to register with Newton |
|---|---|
| LLD: Parking Lot | `https://newton-school.github.io/system-design-playgrounds/lld/parking-lot/v1/` |
| SESD: Riya's Space Canteen (3D) | `https://newton-school.github.io/system-design-playgrounds/sesd/space-canteen/v1/` |

Register the URL exactly as shown, **with the trailing slash**. Without it, GitHub Pages redirects,
and a redirect stops Newton from saving the learner's work.

Other pages (not Newton questions):

- SESD: Meet your instructors, a slideshow at `https://newton-school.github.io/system-design-playgrounds/sesd/instructors/`.
  Its Edit button only saves changes in the viewer's own browser; to change the published page, edit `sesd/instructors/index.html` and push.

Each page also works standalone (outside Newton).

### Score meanings

| Playground | `test_cases_passed` | `test_cases_total` | A run (`client_test_run`) is |
|---|---|---|---|
| Parking Lot | marks earned | 100 | a "Submit step" or "Submit answers" click |
| Space Canteen | problems solved | 12 | landing on an A/B/C answer pad, right or wrong |

Space Canteen loads three.js r128 from its own folder (`three.min.js`, MIT licence), not a CDN,
so school and exam networks that block CDNs still load it.

## Rules for every playground

- **Versioned paths.** Each playground lives at `<track>/<name>/v1/`. Once a version is registered on
  Newton, never change its saved-state shape or score meaning: ship `v2/` and have Newton re-point the question.
- **Trusted origins.** Pages accept messages only from `https://*.newtonschool.co`
  (`NEWTON_HOST_SUFFIXES` in each page). Confirm this with the Newton platform team.
- **Score.** `test_cases_passed` is marks earned (never goes down), `test_cases_total` is the maximum,
  and `all_test_cases_passed` is true only at full marks. A Submit click sends `client_test_run: true`;
  autosaves and replies to Newton's `save` never do.
- **Pushing to `main` deploys** to GitHub Pages straight away.
