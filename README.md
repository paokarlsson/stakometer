# Stakometer

Webbapp för Concept2 SkiErg med PM5-monitor. Den läser effekten drag för drag,
kör passet med målbandet synligt 60 sekunder framåt, och visar W′-balansen och
MPA (maximal tillgänglig effekt just nu) live utifrån en Fitness Signature (PP,
CP, W′). En smart cykeltrainer går också att ansluta över Bluetooth.

Hur appen ska fungera står i [`spec.md`](spec.md) (version 1: modell, pass,
testbatteri, vyer, PM5-protokollet och lagring). Arbetet efter v1 och gränsen
mot [elitledet](https://github.com/paokarlsson/elitledet) står i
[`plan.md`](plan.md).

## Använda

Appen kräver Chrome eller Edge (desktop eller Android), eftersom den använder
WebHID och Web Bluetooth. iOS stöds inte. På startsidan ansluter man PM5 via USB
eller Bluetooth, eller väljer simulatorn. Sedan väljer man ett planerat pass, ett
inbyggt pass, ett maxtest eller Fri åkning. Pass, rådata och signatur sparas
lokalt i webbläsaren (IndexedDB) och kan säkerhetskopieras som JSON.

## Köra lokalt

Kräver Node (CI använder Node 24).

```sh
npm install
npm run dev        # http://localhost:5173, med hot reload
npm test           # enhetstester (Vitest)
npm run typecheck  # typkontroll (tsc)
npm run build      # typkontroll och bygge till dist/
npm run preview    # serverar dist/ på http://localhost:4173
```

WebHID och Web Bluetooth fungerar bara på `localhost` eller HTTPS. Service
workern registreras bara i produktionsbygget, så prova offline-läget med
`npm run build` och `npm run preview`.

Det går också att köra i Docker (se kommentarerna i `compose.yaml`):

```sh
docker compose up -d                                   # dev-server: http://localhost:3001
docker compose run --rm app npm test                   # tester
docker compose --profile preview up --build preview    # produktionsbygget: http://localhost:4173
```

## Publicering

`.github/workflows/pages.yml` kör `npm ci`, `npm test` och `npm run build` och
publicerar `dist/` på GitHub Pages vid push till `main`, eller när den körs för
hand (*workflow_dispatch*). Appen hamnar under
`https://<användare>.github.io/stakometer/`; Vite bygger med relativa sökvägar
(`base: './'`) så att den fungerar under undersökvägen. Aktivera en gång under
*Settings → Pages → Source: GitHub Actions*.

## Filer

- `src/core/`: klocka och händelsebuss
- `src/sources/`: PM5 via USB och Bluetooth, cykeltrainer och simulatorer
- `src/model/`: Fitness Signature, Mortons modell, kurvanpassning, W′-balans och MPA
- `src/workout/`: passformatet, inbyggda pass, planimport och körning av pass
- `src/session/`, `src/storage/`: inspelning, analys, IndexedDB och backup
- `src/ui/`: vyerna och livevyns ritkod
- `tests/`: enhetstester
- `public/`: appikonen, manifestet och service workern

Mer om strukturen i `spec.md` §4.1.

## Installerbar webbapp

Appen går att installera och startar offline. Ikonen ligger i `public/icons/`
(`icon.svg` är källan, plus maskerbar variant och PNG), och
`public/manifest.webmanifest` beskriver appen. Service workern `public/sw.js`
hämtar alltid från nätet först och faller tillbaka på cachen utan nät. Vid
installationen förcachar den startsidan, manifestet och ikonerna, och läser de
hashade JS- och CSS-filerna ur startsidan. Höj cachenamnet (`CACHE` i `sw.js`)
när förcachelistan eller `sw.js` ändras.
