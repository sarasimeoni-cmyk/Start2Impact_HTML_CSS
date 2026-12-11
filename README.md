# Portfolio Personale — Sara Simeoni

Portfolio web realizzato per il Master in UX/UI Design di **Start2Impact University**. Il progetto presenta il mio percorso, il mio metodo di progettazione centrato sulle persone e una selezione di casi studio tra UX, UI e design visivo.

🌐 **Versione online (GitHub Pages):** [https://sarasimeoni-cmyk.github.io/Start2Impact_HTML_CSS/](https://sarasimeoni-cmyk.github.io/Start2Impact_HTML_CSS/)

---

## Struttura del sito

- **`index.html` (Home):** presentazione del profilo, approccio progettuale, competenze chiave e anteprima dei progetti.
- **`progetti.html` (Progetti):** panoramica dei principali lavori realizzati (*Isola Bio*, *OraperOra*, *Tempo per te*, *Soul Path*).
- **`progetto-*.html` (Case Study):** pagine dedicate a ciascun progetto con obiettivi, ricerca utente, wireframe, identità visiva e touchpoint finali.
- **`cv.html` (Curriculum Vitae):** formazione, esperienze, competenze tecniche e strumenti in formato HTML responsive.
- **`contatti.html` (Contatti):** modulo di contatto e collegamenti diretti a LinkedIn e GitHub.

---

## Tecnologie utilizzate

- **HTML5 semantico** (`header`, `main`, `section`, `figure`, `figcaption`, `footer`)
- **CSS3 & Sass (SCSS)** con variabili custom (`:root`), Flexbox, Grid e media query per il layout responsive
- **Bootstrap 5.3** e **Bootstrap Icons**
- **Google Fonts** (*Fraunces* per i titoli e *Plus Jakarta Sans* per i testi)
- **Ottimizzazione asset:** immagini ridimensionate e convertite in formato **WebP**

---

## Come visualizzare il sito in locale

1. Clona il repository:
   ```bash
   git clone https://github.com/sarasimeoni-cmyk/Start2Impact_HTML_CSS.git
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

*(Se usi l'estensione **Live Sass Compiler** su VS Code, ti basta aprire `assets/sass/style.scss` e cliccare su **Watch Sass** nella barra di stato in basso).*