# TERRA — Datenschutzerklärung / Privacy Policy

Öffentlich erreichbare Fassung der Datenschutzerklärung für **TERRA — 3D Earth
Live Wallpaper**. Diese URL wird im Microsoft Partner Center und auf der
Verkaufsseite hinterlegt.

Live: <https://bkaraman430-cell.github.io/terra-privacy/>

## Wie man sie ändert

Die Quelle liegt im Projekt unter `C:\dev\terra-wallpaper\store\datenschutzerklaerung.html`.
Nach einer Änderung dort:

```bash
cp "C:\dev\terra-wallpaper\store\datenschutzerklaerung.html" "C:\dev\terra-privacy\index.html"
cd C:\dev\terra-privacy
git add index.html && git commit -m "Datenschutzerklaerung aktualisiert" && git push
```

GitHub Pages veröffentlicht die Änderung nach etwa einer Minute selbst. **Die URL
darf sich nicht ändern**, solange sie im Partner Center hinterlegt ist — also das
Repository nicht umbenennen und nicht auf privat stellen.

## robots.txt

`robots.txt` sperrt Suchmaschinen aus. Die Seite bleibt für jeden erreichbar, der
die Adresse kennt — sie taucht nur nicht in Suchergebnissen auf. Das ist Absicht:
die Seite enthält eine ladungsfähige Anschrift, die zwar öffentlich sein muss,
aber nicht zwingend auffindbar. Wer das nicht will, löscht die Datei.

## Inhalt

Eine einzelne, in sich geschlossene HTML-Datei, zweisprachig (Deutsch und
Englisch), ohne externe Ressourcen — keine Schriften, keine Skripte, keine Bilder
von fremden Servern.
