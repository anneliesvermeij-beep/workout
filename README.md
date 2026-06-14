# 🔥 Mijn Workout

Een offline workout-app: pittige intervaltraining van 30/45/60 minuten met timers,
geluid en trilling. Kies steeds 2 focusgebieden (Benen, Core, Schouders, Buik, Billen).
Schouderoefeningen zijn polsvriendelijk, en met de optie "Polsen sparen" worden alle
oefeningen met steun op de handen weggelaten.

Alles zit in één bestand (`index.html`) — geen build, geen dependencies.

## Lokaal openen
Dubbelklik `index.html`. (Voor de offline/installeer-functie moet het via een webadres
draaien, zie hieronder — als los bestand werkt de app verder gewoon.)

## Op je telefoon zetten (GitHub Pages)
1. Maak een gratis account op https://github.com
2. Maak een nieuwe repository, bijv. `workout`.
3. Push deze map:
   ```
   git remote add origin https://github.com/<jouw-naam>/workout.git
   git branch -M main
   git push -u origin main
   ```
4. In de repo: **Settings → Pages → Source: "Deploy from a branch" → main / root → Save**.
5. Na ~1 minuut staat de app op: `https://<jouw-naam>.github.io/workout/`
6. Open die link op je telefoon → **Toevoegen aan startscherm** (Android: menu ⋮ /
   iPhone: deel-icoon). Daarna werkt 'm als app, ook offline.

## Een wijziging publiceren
```
git add -A
git commit -m "wat je hebt aangepast"
git push
```
Verhoog bij grote wijzigingen het versienummer `CACHE` bovenin `sw.js` (bijv. `workout-v2`)
zodat telefoons de nieuwe versie ophalen i.p.v. de oude uit de cache.
