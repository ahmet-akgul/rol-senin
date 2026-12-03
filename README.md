# Rol Senin

A Turkish-language acting-career simulation for the browser. Start with auditions, choose which roles to pursue, make decisions on set, and build a filmography over the course of a career.

## Run locally

Requires Python 3 and a modern browser. No package install or build step is needed.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://127.0.0.1:8000), choose a character and select **İlk seçmeye geç**. The nickname and avatar are optional. **Önce oyunu keşfet** opens the dashboard instead. In the first audition, the performance choice goes straight to the result; later auditions still use the usual mini-games. Local progress stays in this browser.

## What’s in this repository

- `index.html`: standalone 1.3.13 web build with HTML, CSS and JavaScript.
- Auditions, role offers, on-set choices, career goals and film credits.
- Interactive season finales, direct first audition and optional guide and selectable visual themes. **35 mm** is the default for new careers; existing theme choices are retained.

This portfolio build does not connect to the production backend. Login, multiplayer/social features and cloud saves are not available here. The Android release, app-signing files, deployment workflows and older web builds are not included. No live deployment is changed by this repository.

Source lineage: [the original web snapshot](https://github.com/ahmet-akgul/monster-district-online/blob/beba571d3558658d0bfe563cccab88f5965aac01/rs136-live.html).
