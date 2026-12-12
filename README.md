# Kotten och tiostavarna

Kotten och tiostavarna is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kottentiostavar.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kottentiostavar

> Bygg talet som Kotten säger. Talet står som siffror och frågan läses upp på svenska; barnet trycker på tiostavar och entalsklossar tills brädan visar rätt antal. Tio ental blir automatiskt en tiostav. Inget måste läsas, ingen tidspress, fel kostar inget. Åk 1–3.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Bygg talet som Kotten säger. Talet står som siffror och frågan läses upp på svenska; barnet trycker på tiostavar och entalsklossar tills brädan visar rätt antal. Tio ental blir automatiskt en tiostav. Inget måste läsas, ingen tidspress, fel kostar inget. Åk 1–3.

![Kotten och tiostavarna](public/kort.png)

**Spela:** https://kottentiostavar.skolappar.org · **På Skolappar:** [skolappar.org/app/kottentiostavar](https://www.skolappar.org/app/kottentiostavar) · öppen källkod (MIT)

## Om appen

Kotten och tiostavarna är ett byggspel för positionssystemet. Kotten säger ett tal ("Bygg fyrtiotre") och talet står som siffror högst upp på skärmen. Barnet bygger talet på brädan med två knappar: en tiostav (tio sammanhängande rutor) och en entalskloss. En ångra-knapp tar bort den sista biten, och när tio ental ligger på brädan förvandlas de automatiskt till en tiostav – spelet visar växlingen i stället för att förklara den.

Blir det för fler bitar än talet säger Kotten "det blev för många, ta bort en" och ångra-knappen pulserar. Inget går förlorat, det finns ingen tidspress och ingen game over. Efter sex tal kommer en resultatruta med stjärnor och en knapp för en runda till.

Nivå 1: tal 11–29 med högst två tiostavar. Nivå 2: tal 30–89. Nivå 3: talen där det gäller att sluta i tid – jämna tiotal (30, 40 … 90) och tal som slutar på nio (19, 29 … 89).

Tiostavarna är ritade som tio sammanhängande rutor, så barnet kan räkna dem med fingret. Fungerar på iPad, dator och telefon, allt ryms på en skärm utan scroll. Ingen inloggning, ingen reklam, inga länkar ut.

Tränar Lgr22 MA.1-3.1.2: "Positionssystemet och hur det används för att beskriva naturliga tal." Källa: Skolverket.

## Läroplanen

Kotten och tiostavarna följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Taluppfattning och tals användning:** Positionssystemet och hur det används för att beskriva naturliga tal. (MA.1-3.1.2)

## Om Skolappar

Kotten och tiostavarna är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kotten och tiostavarna körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.mjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
