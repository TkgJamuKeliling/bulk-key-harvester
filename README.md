![TJK](logo.png)

# AI gateway account registrar

Creates free accounts on **Token Harbor**, **Cloudflare**, **BazaarLink**, **Yeta**, and **Spacehost** and saves their
API keys to text files.

![Token Harbor registrar running in a terminal](snapshot.jpeg)

## What you need

- **Node.js** (free) - https://nodejs.org - click the green **LTS** button and run the installer.
- **Google Chrome, Microsoft Edge, Brave, or Chromium.** Firefox and Safari do not work. Brave is
  the tested one.
- An internet connection.

## How to use it

- **macOS / Linux:** run `./run.sh`
- **Windows:** double-click `run.cmd`

That is all. The file contains the whole tool, so there is nothing to install by hand. The first
run sets itself up once (about a minute) and every later run starts straight away.

It then asks a few simple questions:

1. **Which providers** - tick any of the five. They run at the same time, each writing
   its own file.
2. **Which browser** to use - pick one from the list it found.
3. **How many accounts** to create.
4. **Where to save the keys** - a folder window opens, so you just pick one.
5. **How many seconds to pause** between two accounts.

Then it creates the accounts, confirms each email, and writes the keys. When it is done it prints a
short summary: every account made, and where the files were saved.

## Where the keys go

Each provider writes its own file in the folder you picked:

| Provider | File | One line per account |
| --- | --- | --- |
| Token Harbor | `API-Keys-TokenHarbor.txt` | `email\|API key` |
| Cloudflare | `API-Keys-CloudFlare.txt` | `email\|API key\|account id` |
| BazaarLink | `API-Keys-BazaarLink.txt` | `email\|API key` |
| Yeta | `API-Keys-Yeta.txt` | `email\|API key` |
| Spacehost | `API-Keys-Spacehost.txt` | `email\|API key` |

Everything before the first `|` is the throwaway email that was used. After it comes the API key.
Keep the files safe - the key is the only thing you need afterwards.

**Add them to [9router](https://github.com/decolua/9router):** open the file, select all, copy, and
paste the whole block into 9router's **Bulk Add** field. It pulls the key out of every line for you.

## What it does for you

- **Five providers at once.** Pick any of the five. They work side by side, each in its
  own file.
- **Runs on its own.** You do not sit and watch it. It keeps going until it has made exactly the
  number of accounts you asked for.
- **Gets past the limit on its own.** Each service only allows a few new accounts per network per
  hour. When it hits that limit, the tool switches to another network by itself and carries on. No
  hotspot to turn on, no VPN app to click, nothing to install.
- **Nothing opens on your screen.** The browser runs invisibly the whole time.
- **Never gives up on the first refusal.** If a sign-up is refused, it retries with another
  installed browser, still invisibly.
- **Everything is free.** It uses free throwaway email services for the addresses and Cloudflare's
  free WARP for a fresh network. Thanks to them, this costs nothing.

A log of every run is written next to the key files, in a `runs` folder.

## If something goes wrong

- **It is waiting a long time on the "a few new accounts per hour" message.** That is normal when a
  network is out of quota. The tool changes network by itself, but a mobile hotspot or a VPN makes it
  finish faster. You can also just leave it running.
- **The first run seems stuck on a setup step.** It is downloading a small helper, about a minute on
  a slow connection. If it still fails, open `~/.opencode-registrar/launcher.log`
  (Windows: `%USERPROFILE%\.opencode-registrar\launcher.log`) and send it along - it says exactly
  what went wrong.
- **A provider keeps being refused.** Try a different browser, or run it again later.
