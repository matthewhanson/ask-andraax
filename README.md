# Ask Andraax

<https://andraax.vroomfogle.com>: ask Andraax, ancient Loari Loremaster of the Shadow World
(Kulthea), about its lore. He knows a great deal and says rather less.

This repository only publishes the site. The app is
[nomikos-ui](https://github.com/matthewhanson/nomikos-ui), built with `VITE_SITE=andraax`; the same
code serves the Scribe at nomikos.vroomfogle.com. Andraax himself (his voice, and what he will and
won't say) lives in the `nomikos` service, `personas/andraax.md`.

Deploy: each push to nomikos-ui `main` dispatches this repository's workflow (its deploy job calls
the GitHub API with the `ANDRAAX_DEPLOY_TOKEN` secret), which builds nomikos-ui and publishes it to
GitHub Pages. Pushing here, or running the workflow by hand, does the same:

```bash
gh workflow run deploy.yml -R matthewhanson/andraax.vroomfogle.com          # nomikos-ui main
gh workflow run deploy.yml -R matthewhanson/andraax.vroomfogle.com -f ref=<sha>
```
