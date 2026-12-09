# Portfolio Personale — Sara Simeoni

Portfolio web realizzato per il Master in UX/UI Design di **Start2Impact University**[cite: 1, 8]. Il progetto presenta il mio percorso, il mio metodo di progettazione centrato sulle persone e una selezione di casi studio tra UX, UI e design visivo[cite: 3, 4, 7].

🌐 **Versione online (GitHub Pages):** [https://sarasimeoni-cmyk.github.io/Start2Impact_HTML_CSS/](https://sarasimeoni-cmyk.github.io/Start2Impact_HTML_CSS/)

---

## Struttura del sito

- **`index.html` (Home):** presentazione del profilo, approccio progettuale, competenze chiave e anteprima dei progetti[cite: 4, 6].
- **`progetti.html` (Progetti):** panoramica dei principali lavori realizzati (*Isola Bio*, *OraperOra*, *Tempo per te*, *Soul Path*)[cite: 7, 10].
- **`progetto-*.html` (Case Study):** pagine dedicate a ciascun progetto con obiettivi, ricerca utente, wireframe, identità visiva e touchpoint finali[cite: 10].
- **`cv.html` (Curriculum Vitae):** formazione, esperienze, competenze tecniche e strumenti in formato HTML responsive[cite: 8].
- **`contatti.html` (Contatti):** modulo di contatto e collegamenti diretti a LinkedIn e GitHub[cite: 9].

---

## Tecnologie utilizzate

- **HTML5 semantico** (`header`, `main`, `section`, `figure`, `figcaption`, `footer`)
- **CSS3 & Sass (SCSS)** con variabili custom (`:root`), Flexbox, Grid e media query per il layout responsive[cite: 3]
- **Bootstrap 5.3** e **Bootstrap Icons**
- **Google Fonts** (*Fraunces* per i titoli e *Plus Jakarta Sans* per i testi)[cite: 5]
- **Ottimizzazione asset:** immagini ridimensionate e convertite in formato **WebP**

---

## Come visualizzare il sito in locale

1. Clona il repository:
   ```bash
   git clone [https://github.com/sarasimeoni-cmyk/Start2Impact_HTML_CSS.git](https://github.com/sarasimeoni-cmyk/Start2Impact_HTML_CSS.git)
   cd Start2Impact_HTML_CSS
   ```
2. Avvia un server locale nella cartella principale (ad esempio con `npx serve`):
   ```bash
   npx serve .
   ```
3. Apri nel browser l'indirizzo locale mostrato nel terminale (es. `http://localhost:3000`).

---

## Compilazione Sass (SCSS)

Per modificare gli stili e ricompilare il file CSS principale:

```bash
sass --watch assets/sass/style.scss:assets/css/style.css
```