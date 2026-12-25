# Benjamin Bismuth — portfolio GEOINT et cartographie

**Site : [bismuthbenjamin.github.io/portfolio](https://bismuthbenjamin.github.io/portfolio/)**

Analyste GEOINT et IMINT en formation (master 1 SENTINELLES, Lyon 3 et Saint-Étienne).
Je recherche une alternance à partir de septembre 2027, pour le master 2 Géopolitique-GEOINT de Sorbonne Université.

## Dossiers

| Dossier | Thème | Données | Outils |
|---|---|---|---|
| [À quel rythme s'étend la mine de Rubaya ?](https://bismuthbenjamin.github.io/portfolio/#rubaya) | GEOINT, détection de changements, Nord-Kivu | Sentinel-2, CIR, USGS | Google Earth Engine, Illustrator, InDesign |
| [Trois Israël et une frontière invisible](https://bismuthbenjamin.github.io/portfolio/#israel) | Géographie électorale | Commission électorale centrale, CBS, OCHA | QGIS, Python |
| [Où la canicule tue-t-elle dans le Val-de-Marne ?](https://bismuthbenjamin.github.io/portfolio/#canicule) · [carte interactive](https://bismuthbenjamin.github.io/portfolio/carte.html) | Santé et environnement | Insee, Institut Paris Region, IGN | QGIS, Leaflet |
| [Protester au Liban et à Bahreïn](https://bismuthbenjamin.github.io/portfolio/#liban-bahrein) | Note exploratoire | ACLED | Tableur |
| [Dossier hebdomadaire sur l'Amérique](https://bismuthbenjamin.github.io/portfolio/#amerique) | Cartographie géopolitique | OpenStreetMap, Natural Earth, Terrain Tiles | QGIS, Python |
| [Plans piétons pour quatre communes](https://bismuthbenjamin.github.io/portfolio/#pietons) | Cartographie urbaine, exemples non commandés | OpenStreetMap, MEL, Ilévia, Île-de-France Mobilités | QGIS, Python, GDAL |

Chaque dossier part d'une question précise et d'une hypothèse que les données peuvent contredire.
Les choix de méthode, les seuils et les limites des données sont écrits dans le dossier lui-même.

## Contact

[LinkedIn](https://www.linkedin.com/in/benjamin-bismuth-745938334/) · [CV (PDF)](https://bismuthbenjamin.github.io/portfolio/assets/pdf/cv-benjamin-bismuth.pdf)

---

## Notes techniques

Site statique (HTML, CSS, JavaScript, sans dépendance ni étape de construction), publié par GitHub Pages depuis la branche `main`. Seule la carte interactive charge Leaflet depuis un CDN.

| Fichier | Rôle |
|---|---|
| `index.html`, `style.css`, `app.js` | Accueil et lecteur de dossiers (double page, clavier, balayage tactile) |
| `carte.html`, `carte.css`, `carte.js` | Carte interactive du Val-de-Marne ; données dans `assets/data/` |
| `cv.html`, `cv.css`, `cv.js` | CV ; le contenu se modifie en haut de `cv.html` |

**Ajouter un dossier**

1. Exporter les pages en JPEG dans `assets/img/<id>/` (`cover-01.jpg`, puis `s-02.jpg`, `s-03.jpg`…) :
   ```
   pdftoppm -jpeg -jpegopt quality=78 -scale-to-x 1500 -scale-to-y -1 -f 2 -l N dossier.pdf assets/img/<id>/s
   ```
2. Ajouter l'entrée dans `DOSSIERS`, en haut de `app.js`.
3. Copier un bloc `<section class="dossier">` dans `index.html`. Sur chaque image, `data-page` indique la page où s'ouvre le lecteur (0 = couverture, 1 = `s-02`, etc.).

**Mettre à jour le CV** : modifier `cv.html`, l'ouvrir dans le navigateur, « Imprimer ou enregistrer en PDF », puis remplacer `assets/pdf/cv-benjamin-bismuth.pdf` et l'aperçu `assets/img/cv/cv-01.jpg`.

Après une modification de `style.css` ou `app.js`, augmenter le numéro `?v=` dans `index.html` pour que les navigateurs rechargent le fichier.
