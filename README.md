# system-design-playgrounds

Interactive system design playgrounds, built to embed in the Newton School platform as
**client-evaluated** game questions (Newton Game Integration Contract v1.3).

Hosted on GitHub Pages: https://newton-school.github.io/system-design-playgrounds/

## Playgrounds

| Playground | URL to register with Newton |
|---|---|
| LLD: Parking Lot | `https://newton-school.github.io/system-design-playgrounds/lld/parking-lot/v1/` |

Register the URL exactly as shown, **with the trailing slash**. Without it, GitHub Pages redirects,
and a redirect stops Newton from saving the learner's work.

Each page also works standalone (outside Newton), saving progress to localStorage.

## Rules for every playground

- **Versioned paths.** Each playground lives at `<track>/<name>/v1/`. Once a version is registered on
  Newton, never change its saved-state shape or score meaning: ship `v2/` and have Newton re-point the question.
- **Trusted origins.** Pages accept messages only from `https://*.newtonschool.co`
  (`NEWTON_HOST_SUFFIXES` in each page). Confirm this with the Newton platform team.
- **Score.** `test_cases_passed` is marks earned (never goes down), `test_cases_total` is the maximum,
  and `all_test_cases_passed` is true only at full marks. A Submit click sends `client_test_run: true`;
  autosaves and replies to Newton's `save` never do.
- **Pushing to `main` deploys** to GitHub Pages straight away.
