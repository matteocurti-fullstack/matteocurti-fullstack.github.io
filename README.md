# Matteo Curti — portfolio

Sito personale statico pubblicato su GitHub Pages:
<https://matteocurti-fullstack.github.io/>

## Sviluppo locale

```powershell
npm install
npm run dev
```

La build di produzione si verifica con:

```powershell
npm run build
```

Oltre al controllo TypeScript e alla build Vite, il comando pre-renderizza le
route pubbliche e verifica automaticamente contenuto iniziale, metadati, CSP
e corrispondenza fra canonical e sitemap.

Ogni push su `main` avvia il workflow `.github/workflows/deploy-pages.yml`.
GitHub Pages ospita soltanto il bundle statico React/Vite: nessun token,
database, backend o dato cliente deve essere aggiunto al repository.

## Pagine e indicizzazione

Oltre alla home, la build genera URL statici e indicizzabili per l'hub
`/servizi/`, i cinque servizi principali, `/approfondimenti/`, le guide
editoriali e `/chi-sono/`. Dopo la build Vite, `npm run prerender` inserisce
nel relativo HTML il rendering iniziale di ogni pagina che monta l'app in
`#root`; contenuto, navigazione e link restano quindi disponibili anche senza
JavaScript. Il client idrata poi lo stesso markup. Le pagine sono definite
nelle relative cartelle con `index.html`; contenuti e componenti condivisi
vivono in `src/content.ts` e `src/App.tsx`.

Quando si aggiunge una pagina pubblica bisogna aggiornare anche
`public/sitemap.xml`. Il file `public/google2332d652f93740bd.html` mantiene
la verifica Google Search Console e non deve essere rimosso.

Ogni pagina pubblica conserva title, descrizione, canonical e dati strutturati
JSON-LD nel proprio `<head>`. Il markup descrive soltanto informazioni visibili
e verificabili: non aggiungere prezzi, recensioni, risultati cliente, località
o dettagli societari senza una fonte pubblicabile e autorizzata.

Il footer e i dati strutturati `Person` riportano i profili pubblici GitHub e
LinkedIn. Se uno di questi URL cambia, aggiorna sia `src/content.ts` sia tutte
le pagine che dichiarano `Person`; `npm run check:static` segnala eventuali
disallineamenti del profilo LinkedIn.

La home include inoltre un'anteprima Open Graph orizzontale per LinkedIn e
altri social in `public/social/portfolio-linkedin-preview-1200x627.png`.
Per rigenerarla dopo una modifica al messaggio o alla grafica, eseguire:

```powershell
.\scripts\generate-social-preview.ps1
```

Poi verificare `npm run build` e aggiornare manualmente l'anteprima già
pubblicata su LinkedIn: le piattaforme social possono mantenere una cache
dell'immagine precedente.

## Contenuti

Il sito presenta servizi, metodo e progetti personali in modo trasparente.
Ogni risultato attribuito a un cliente richiede una fonte, una metrica e
un'autorizzazione esplicita prima della pubblicazione.

Gli approfondimenti sono guide operative. Un progetto personale può comparire
come caso di studio tecnico solo se viene dichiarato esplicitamente come tale:
mai come risultato di un cliente, mai con dati, nomi, contenuti o metriche non
pubblicabili. Ogni guida deve partire da un problema osservabile, collegare in
modo naturale un servizio e terminare con una CTA coerente, senza presentare
esempi ipotetici come risultati di clienti reali.

## Piano editoriale e bozze

Il backlog, le regole editoriali e le bozze non ancora pubblicate vivono in
[docs/editorial-plan.md](docs/editorial-plan.md) e `docs/drafts/`. Questi file
non sono inclusi nella build del sito: una guida diventa pubblica soltanto dopo
revisione, integrazione in `src/content.ts`, creazione della pagina statica SEO
e aggiornamento della sitemap.

## Copyright and Usage

Copyright (c) 2026 Matteo Curti. All rights reserved.

This public portfolio repository contains original materials and software protected by copyright law.

Except for permissions expressly granted under the applicable GitHub Terms of Service (including the right to view and fork this public repository within GitHub), no general license is granted to reproduce, modify, distribute, sublicense or commercially exploit the original works without explicit written permission from the copyright holder.

Third-party materials remain subject to their respective copyright and license terms. See the [LICENSE](LICENSE) file for the applicable copyright notice.
