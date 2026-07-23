# FS4 Rookie Game

Een leer-app voor FS4 skydiving (Rookie-klasse). Oefen het herkennen van figuren en blokken, met tijdregistratie, highscores en een blok-editor met FAI inter-annotaties.

## Live spelen

Als GitHub Pages is ingeschakeld, staat de app op:

```
https://<jouw-gebruikersnaam>.github.io/<repo-naam>/
```

## GitHub Pages inschakelen

1. Upload `index.html` (en deze `README.md`) naar je repository.
2. Ga naar **Settings → Pages**.
3. Kies bij **Source** de branch `main` en map `/ (root)`.
4. Klik **Save**. Na een minuutje is de app bereikbaar op de URL hierboven.

## Functies

- **Figuren- en blokherkenning** in de Rookie-klasse (A / AA / AAA)
- **Tijdregistratie** die doorloopt tijdens penalty's
- **Toetsenbordbesturing** — letters A–Q en cijfers 01–09
- **Highscore** in een apart venster, per speler de beste tijd
- **Blok-editor** met sleepbare inter-annotaties (draairichting, graden) volgens FAI-notatie
- Alle voortgang wordt lokaal opgeslagen in de browser (localStorage)

## Techniek

Eén zelfstandig HTML-bestand met ingebouwde CSS en JavaScript. Geen build-stap, geen dependencies. Werkt volledig client-side.

---

Meer info: [www.k-leef.com](https://www.k-leef.com)
