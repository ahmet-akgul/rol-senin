# Rol Senin

A browser-based acting-career simulation. Read for a role, choose how to deliver the line, and build a filmography one credit at a time. A good audition can earn a role, but the career also depends on how you spend your time and energy.

**[Play the web game (Turkish / English)](https://rolsenin.vercel.app/)** · **[Run the offline demo (Turkish)](#run-the-offline-demo)**

![Rol Senin 35 mm web preview: the desktop career dashboard shows money, fame, acting skill and energy; the mobile audition shows the director’s note and three delivery choices.](docs/35mm-screenshot-strip.webp)

*Actual screens from the 35 mm web preview with a fictional player. The audition prompt in the preview is newer than the one in the live or offline build.*

[Full career screenshot](docs/35mm-career-preview.webp) · [Full audition screenshot](docs/35mm-audition-preview.webp)

## A 30-second tryout

Once the [offline demo](#run-the-offline-demo) is open:

1. Pick a character, enter a name, and choose **İlk seçmeye geç** (“Go to the first audition”).
2. In **Pulse Soda Reklamı**, pick one of the three line deliveries. Your choice changes the odds; it doesn’t guarantee the role.
3. Read the casting result, then close it to see how the audition changed your career day and energy. If you land the role, it’s added to your filmography.

## What I built

| Design decision | How it works |
| --- | --- |
| Make a player choice matter without making success automatic. | An audition starts with a base chance. The performance choice modifies that chance, then a random draw decides the outcome. The audition costs energy and advances the career day even if the player doesn’t get the role. |
| Connect a single audition to the rest of the career. | A successful audition updates money, fame, followers, and acting skill, and records the role in the filmography. Later decisions on set can affect career progress and events across a TV season. |
| Make the portfolio demo work without an account. | The standalone HTML, CSS, and JavaScript demo persists progress and theme settings in the browser. Account login, cloud career sync, and online social features belong to the separate hosted build. |

## Run the offline demo

From the repository directory, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://127.0.0.1:8000). No installation beyond Python, API keys, or login is needed. The offline demo is in Turkish and saves progress in this browser. To explore before auditioning, select **Önce oyunu keşfet** (“Explore the game first”).

![Offline Rol Senin gameplay: create a character, choose an audition performance, win a role and open the filmography.](docs/rol-senin-gameplay.gif)

*Recording from the offline 1.3.13 portfolio demo with the 35 mm theme. The hosted build can look different.*

## Source and deployment

- [`main`](https://github.com/ahmet-akgul/rol-senin/tree/main) is the standalone Turkish portfolio demo linked above.
- [`live-film35`](https://github.com/ahmet-akgul/rol-senin/tree/live-film35) is the release branch for the hosted Vercel game. The hosted game offers Turkish and English.
- [Original web snapshot](https://github.com/ahmet-akgul/monster-district-online/blob/beba571d3558658d0bfe563cccab88f5965aac01/rs136-live.html) documents the offline demo’s source lineage.

Android releases and signing files are not included.
