QuizHub
Een Nederlandstalige quizsite met 9 categorieën, een Mix-modus, munten, levels, dagelijkse taken, streaks en een winkel met upgrades, banners en nametags.
Zelf online zetten met GitHub Pages
Maak een gratis account op https://github.com
Maak een nieuwe repository, bijvoorbeeld `quizhub`, en zet die op Public.
Upload `index.html`, `.nojekyll` en deze `README.md` naar de repository (knop "Add file" → "Upload files").
Ga naar Settings → Pages. Kies bij "Build and deployment" de optie Deploy from a branch, kies branch main en map / (root), en klik op Save.
Na een paar minuten staat je site op `https://JOUWNAAM.github.io/quizhub/`.
Wat werkt op GitHub Pages
Solo quizzen, categorieën, Mix en het kiezen van het aantal vragen werken.
Multiplayer, chat, ranglijst, de online-lijst en het opslaan van munten en voortgang werken niet. Die functies draaien op de database van Claude en hebben een eigen database nodig (bijvoorbeeld Firebase of Supabase) om ook op een eigen site te werken.
Vragen toevoegen
Open `index.html` en zoek de lijst `var C=[`. Elke vraag heeft de vorm:
```js
["Vraag?",["Juist antwoord","Fout 1","Fout 2","Fout 3"],"Uitleg (mag leeg zijn)"],
```
Het eerste antwoord is altijd het juiste. De volgorde wordt tijdens het spel automatisch geschud.
