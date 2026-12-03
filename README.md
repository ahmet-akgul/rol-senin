# Rol Senin

A Turkish-language acting-career simulation for the browser. Start with an audition, make on-set decisions, and build a filmography one role at a time.

**[Play the live game](https://rolsenin.vercel.app/)** · **[Run the offline demo](#run-the-offline-demo)**

![Rol Senin gameplay: create a character, pick a performance at an audition, win a role, and view your filmography](docs/rol-senin-gameplay.gif)

*Gameplay captured in the offline 1.3.13 demo with the 35 mm theme. The live game uses a separate build, so some screens differ.*

## What I built

| Feature | How it works |
| --- | --- |
| Auditions and career progression | A role asks for a performance choice. The outcome updates energy, money, reputation, and film credits. The first audition is streamlined; later auditions can use a mini-game. |
| Sets and series | On-set decisions affect the career, and series can lead to season events and new choices. |
| Saves and appearance | The offline demo saves progress and theme preference in the browser. New careers default to **35 mm**, a cinema-inspired theme. |
| Online play | The live game has account login, cloud career sync, and social features such as chat and project invitations. These are not available in the offline demo. |

## Run the offline demo

The `main` branch contains a standalone HTML/CSS/JavaScript demo. No dependencies or build step are needed. From the repository directory, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://127.0.0.1:8000), choose a character, and select **İlk seçmeye geç**. To explore the dashboard first, select **Önce oyunu keşfet**. Progress stays in this browser.

## Source and deployment

- [`main`](https://github.com/ahmet-akgul/rol-senin/tree/main): offline portfolio demo shown above.
- [`live-film35`](https://github.com/ahmet-akgul/rol-senin/tree/live-film35): Vercel release branch for the existing online game.
- [Original web snapshot](https://github.com/ahmet-akgul/monster-district-online/blob/beba571d3558658d0bfe563cccab88f5965aac01/rs136-live.html): source lineage for the offline demo.

Android release and app-signing files are not included.
