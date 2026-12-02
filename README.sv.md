# Hello Web

Min första HTML-sida från 2023 ser bra ut på skärmen, men en skärmläsare läser upp kattungen som "bild, inget namn" och hittar rubriker som hoppar från h1 till h3 till h5. Efter lektionen kan du förklara varför en sida som ser rätt ut ändå kan läsas fel, och laga just den här med tre ändringar.

Lektion 1 av 4 i Webbkursen, en kort webbkurs byggd på mina första kursuppgifter. Live: [hello-web-kappa.vercel.app](https://hello-web-kappa.vercel.app/) · English: [README.md](README.md)

## Två träd bakom varje sida

Webbläsaren gör om källkoden till ett DOM-träd. Ur det bygger den ett andra träd, tillgänglighetsträdet, där varje nod har en roll och ett namn. Det är det trädet en skärmläsare läser, inte pixlarna. Rubriknivåerna blir en struktur att hoppa i, `<main>` blir ett landmärke och bildens `alt` blir bildens namn. CSS ändrar inget av det: en `<h5>` med stor stil är fortfarande en rubrik på nivå 5.

Sidan från 2023 skrevs för ögat. Varje rad beskriver elementet den står i: en stor rubrik, brödtext, en röd rad, en mellanstor rubrik, en länk till Aftonbladet, en liten centrerad rubrik och en kattunge bredvid en rad i Comic Sans. Rubriknivåerna valdes efter storlek, centreringen kom från `<center>` och bilden saknade `alt`. För en skärmläsare blir det en struktur med två överhoppade nivåer, inga landmärken och en bild utan namn. Lektionen är byggd kring det glappet mellan vad sidan visar och vad den säger.

## Vad sidan ber dig göra

"Laga min första sida" lägger koden från 2023 i en editor bredvid en förhandsvisning som uppdateras medan du skriver. Tre kontroller körs:

1. Rubrikordning. Första rubriken är en `h1`, och ingen rubrik ligger mer än en nivå djupare än den före.
2. Alt-text. Varje bild har ett `alt` på minst tre tecken.
3. Ingen `<center>`. Taggen är borta och `text-align: center` finns någonstans i koden.

När alla tre är gröna markeras lektionen som klar i kursraden. "Börja om" tar tillbaka originalet.

Två delar av sidan förbereder dig. "Då och nu" lägger sidan från 2023 och dagens version på varandra under ett reglage, bredvid den gamla koden och de fem ändringar som skiljer dem åt. Anatomisidan (`anatomi.html`) visar koden från 2023 som fyra lager som räknas fram ur koden: DOM-trädet, rubrikstrukturen med de överhoppade nivåerna markerade, landmärkena och tillgänglighetsträdet uppläst i den ordning en skärmläsare tar det. En knapp byter till en semantisk version av samma text, och alla lager ändras med den.

## Hur sidan är byggd

Ren HTML, CSS och JavaScript, utan byggsteg och utan ramverk.

- `index.html` är lektionen. `original.html` är texten från 2023 med semantisk kod och en stilmall (`style.css`), och lektionen visar den i en ram.
- `lab.js` har koden från 2023 ordagrant som en sträng och sköter jämförelsen mellan då och nu. `challenge.js` tolkar dina ändringar med `DOMParser`, kör de tre kontrollerna och visar förhandsvisningen i en sandlådad iframe.
- `anatomy.js` tolkar båda versionerna och räknar fram roller och namn för de element som finns på de två sidorna, enligt [HTML-AAM](https://www.w3.org/TR/html-aam-1.0/) och [accname 1.2](https://www.w3.org/TR/accname-1.2/). Modellen täcker bara de elementen, och uppläsningen är ungefärlig eftersom VoiceOver, NVDA och JAWS formulerar sig olika.
- `course.css` och `course.js` ritar kursraden, länken till nästa lektion och rörelseknappen. Filerna är byte för byte lika i alla fyra lektioner. Framstegen sparas i `localStorage`, som hör till en enda sajt, så kurslänkarna bär dem vidare till de andra lektionerna som `#done=1,2`. Rörelse är på från början; pausknappen stänger av den och valet sparas.

Sajten ligger på Vercel och byggs om vid varje push till `master`.

## Köra och testa

```
git clone https://github.com/abdimannor/hello-web.git
cd hello-web
python3 -m http.server 8751
```

Öppna sedan http://127.0.0.1:8751/.

```
npm ci
npx playwright install chromium firefox webkit
npm test
```

Playwright-sviten körs i Chromium, Firefox och WebKit och startar en egen server på port 8751. `npx playwright test --project=chromium` kör den i en enda webbläsare. Den fallerar vid konsolfel och misslyckade anrop, kör axe-core på varje sida och på anatomisidans semantiska vy, kontrollerar rubrikstruktur, landmärken och bildnamn i båda anatomiversionerna, bekräftar att koden från 2023 på anatomisidan är den i `lab.js`, testar rörelseknappen när reducerad rörelse är påslagen och jämför `course.css` och `course.js` med kontrollsummorna i `tests/course.sha256`. CI kör samma svit (`.github/workflows/test.yml`) och en kontroll av HTML och lokala länkar (`check.yml`).

## Kursen

1. Hello Web: vad ett element betyder, oberoende av hur det ser ut (den här lektionen)
2. [Tech World](https://github.com/abdimannor/tech-world): en extern stilmall, och varför en klass slår en elementselektor ([live](https://tech-world-zeta.vercel.app/))
3. [Link Lab](https://github.com/abdimannor/link-lab): länkens tillstånd, och varför ordningen avgör färgen ([live](https://link-lab-flax.vercel.app/))
4. [Dress Code](https://github.com/abdimannor/dress-code): extern, intern och inline-CSS, och vilken regel som vinner kaskaden ([live](https://dress-code-bay.vercel.app/))

Nästa lektion: [2, Tech World](https://github.com/abdimannor/tech-world).

## Licens

MIT, se [LICENSE](LICENSE).
