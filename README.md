# Uppfinnarlabbet – från behov till färdig lösning, teknik åk 4–6

Uppfinnarlabbet – från behov till färdig lösning, teknik åk 4–6 is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://uppfinnarlabbet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/uppfinnarlabbet

> Teknikutvecklingens fem faser: barnet sätter stegen i rätt ordning för 15 uppfinningar – behov, undersökning, förslag, konstruktion och utprövning. Förinspelad röst, tre nivåer med 3, 4 och 5 steg. Teknik åk 4–6.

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

Teknikutvecklingens fem faser: barnet sätter stegen i rätt ordning för 15 uppfinningar – behov, undersökning, förslag, konstruktion och utprövning. Förinspelad röst, tre nivåer med 3, 4 och 5 steg. Teknik åk 4–6.

![Uppfinnarlabbet – från behov till färdig lösning, teknik åk 4–6](public/kort.png)

**Spela:** https://uppfinnarlabbet.skolappar.org · **På Skolappar:** [skolappar.org/app/uppfinnarlabbet](https://www.skolappar.org/app/uppfinnarlabbet) · öppen källkod (MIT)

## Om appen

Uppfinnarlabbet tränar teknikutvecklingens faser: identifiering av behov, undersökning, förslag till lösningar, konstruktion och utprövning – Lgr22 TK.4-6.3.1.

Varje uppgift börjar med en kort rad om något som inte fungerar: muggen som går sönder när den tappas, stödet som vinglar, saxen som klipper snett. Under den ligger en bricka med de blandade stegen, och barnet trycker dem i rätt ordning – stegen flyttar upp på spåret och fasen tänds i fasraden (öga för behov, lupp för undersökning, penna för förslag, skiftnyckel för konstruktion, bock för utprövning).

Nivå 1, tre steg: det enkla förloppet behov – konstruktion – utprövning.
Nivå 2, fyra steg: undersökningen kommer in mellan behovet och förslaget.
Nivå 3, fem steg: hela kedjan, och undersökningen är alltid steget före förslaget.

15 uppfinningar i tre nivåer, stjärna bara när rundan görs utan fel, ledtråd som sägs och skrivs efter ett fel och puls på rätt steg efter två. Ingen bestraffning, ingen timer – fel kostar bara stjärnan och barnet provar igen. All text läses upp med förinspelad röst (105 repliker), inga konton, ingen reklam, inga länkar ut.

För dig som är vuxen: appen tränar faserna i teknikutvecklingsarbetet och ger barnet en modell att återberätta – först tar man reda på vad som behövs, sedan undersöker man, föreslår, bygger och provar.

## Läroplanen

Uppfinnarlabbet följer Lgr22 och tränar det här centrala innehållet:

- **Teknik, åk 4–6 – Arbetsmetoder för utveckling av tekniska lösningar:** Teknikutvecklingsarbetets olika faser: identifiering av behov, undersökning, förslag till lösningar, konstruktion och utprövning. (TK.4-6.3.1)
- **Teknik, åk 4–6 – Arbetsmetoder för utveckling av tekniska lösningar:** Egna konstruktioner där man använder mekanismer, elektriska kopplingar samt hållfasta och stabila strukturer. (TK.4-6.3.2)

## Om Skolappar

Uppfinnarlabbet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Uppfinnarlabbet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Bygg om rösten

```
SHIPHOLM_API_KEY=... python3 mp3.py
node verify.cjs
```

`mp3.py` läser `public/data.js` med node och plockar ut exakt de strängar appen
säger, inklusive de ihopsatta ("Inte det första. " + nivåns ledtråd). Nyckeln
ligger i miljön, aldrig i repot.

## Publicering

Push till `main` → Shipholm bygger → `https://uppfinnarlabbet.shipholm.dev/`.
Ingen byggkedja utöver Dockerfile (nginx + `public/`).

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
