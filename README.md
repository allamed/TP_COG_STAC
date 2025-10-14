# TP – Découvrir STAC & afficher un COG (Web + QGIS)

## Objectifs pédagogiques

À l’issue de ce TP, vous saurez :

* Expliquer simplement **raster**, **GeoTIFF**, **COG** et **STAC**.
* Ouvrir un **catalogue STAC** dans un navigateur et filtrer une zone/période.
* Récupérer l’URL d’un **asset COG** (ex. Sentinel‑2 *True Color* `TCI.tif`).
* **Afficher** ce COG dans un viewer web **et dans QGIS**.
* Comprendre **streaming partiel**, **pyramides d’aperçus** (overviews) et **IFD** (table des matières de l’image).

---

## Pré‑requis

* Un navigateur récent (Chrome/Firefox/Edge).
* Connexion Internet.
* QGIS ≥ 3.22 (ou récent).

---

## 0) Rappels express (5 lignes chacun)

**Raster** : une grille régulière de pixels (comme une photo). Chaque pixel = une valeur (couleur, altitude, indice…).

**GeoTIFF** : un fichier TIFF qui contient en plus la **géolocalisation** (où l’image se place sur la Terre, la résolution, le système de coordonnées…).

**COG** (*Cloud‑Optimized GeoTIFF*) : un GeoTIFF **rangé** pour le cloud : tuiles internes + aperçus multi‑résolution + métadonnées en tête ⇒ on peut lire **seulement** ce qui est visible ("streaming partiel").

**STAC** (*SpatioTemporal Asset Catalog*) : un **standard** qui décrit *quoi/où/quand/comment* des données (Items, Collections) pour **les trouver** et **y accéder** facilement sur le web. Les Items contiennent des **assets** (souvent des COG).

---

## 1) Ouvrir un catalogue STAC dans le navigateur

1. Ouvrez le **STAC Browser Earth Search** :

   * URL d’exemple : `https://radiantearth.github.io/stac-browser/#/external/earth-search.aws.element84.com/v1`
2. Dans **Collections**, choisissez **sentinel-2-l2a**.
3. Cliquez **Search** pour afficher la carte.
4. Filtres (panneau gauche) :

   * **Zone** : zoomez sur le **Maroc** et, si disponible, dessinez un rectangle.
   * **Dates** : choisissez une plage (ex. l’année en cours).
   * **Cloud cover** : `< 20` pour des images dégagées.
5. Lancez la recherche → Liste d’**Items** (scènes) + empreintes sur la carte.

> **Vocabulaire STAC**
>
> * **Collection** : ensemble homogène (ex. toutes les scènes Sentinel‑2 L2A).
> * **Item** : une **scène** (date, emprise, liens vers fichiers).
> * **Asset** : un fichier associé (ex. `TCI.tif`, `B04.tif`, `metadata.json`).

---

## 2) Récupérer un asset COG (`TCI.tif`)

1. Ouvrez un **Item** (cliquez dans la liste).
2. Descendez jusqu’à **Assets**.
3. Repérez l’asset **`visual`** ou **`TCI`** (True Color Image) → c’est un **COG** RGB prêt à l’affichage.
4. **Copiez l’URL** (clic droit → Copier l’adresse du lien). Elle ressemble à :

```
https://sentinel-cogs.s3.us-west-2.amazonaws.com/sentinel-s2-l2a-cogs/<MGRS>/<YYYY>/<M>/<S2...>/TCI.tif
```

> ✅ `TCI.tif` évite tout réglage de bandes : idéal pour la première visualisation.

---

## 3) Afficher le COG dans un viewer web (1 minute)

1. Ouvrez `https://cogeo.org/map/`.
2. **Add Layer** → collez l’URL `.../TCI.tif` → Valider.
3. Zoomez/dézoomez, déplacez‑vous.

**Si rien ne s’affiche** : l’URL doit être publique et accepter les requêtes depuis le navigateur (CORS). Essayez un autre Item ; les `sentinel-cogs` fonctionnent très bien.

---

## 4) Afficher le même COG dans **QGIS** (méthode cloud, sans téléchargement)

### 4.1 Ajouter la couche par URL

1. Ouvrez **QGIS**.
2. Menu **Couches** → **Ajouter une couche** → **Ajouter une couche Raster…**.
3. Dans la boîte **Gestionnaire des sources de données** :

   * Onglet **Protocole** (ou **Protocole HTTP(S)/Cloud** selon version).
   * Collez l’URL du **COG** `.../TCI.tif` dans **URI**.
   * Laissez les autres options par défaut (QGIS/GDAL gère l’accès distant).
4. **Ajouter**. La couche apparaît et s’affiche.

> 💡 QGIS lit le COG **à la volée** via GDAL (accès HTTP range). Pas besoin de télécharger le fichier complet.

### 4.2 Ajuster l’affichage

* **TCI (RGB prêt)** : rien à faire, c’est déjà en couleurs naturelles.
* **Multibandes personnalisé** : clic droit sur la couche → **Propriétés** → **Symbologie** → **Couleur multi‑bandes** puis choisissez l’ordre des bandes (ex. **R=4, V=3, B=2** ou **R=8, V=4, B=3**).
* **Mono‑bande (altitude/indice)** : **Symbologie** → **Pseudocolor** → choisissez une palette et réglez **Min/Max**.

### 4.3 (Option) Si les bandes sont **séparées** (B02/B03/B04 en fichiers distincts)

1. **Raster** → **Divers** → **Construire un raster virtuel (VRT)**.
2. Ajoutez `B04.tif`, `B03.tif`, `B02.tif` (dans cet ordre) → cochez **Bandes séparées** → **Exécuter**.
3. Chargez le **VRT** obtenu → **Symbologie** → **Couleur multi‑bandes** (R=Band1, V=Band2, B=Band3).

> 🔎 Le VRT *n’assemble pas physiquement* : il référence les fichiers distants et QGIS ne lit que les **tuiles nécessaires**.

### 4.4 Conseils performance

* Évitez de multiplier les couches distantes lourdes simultanément.
* Si l’affichage est lent : zoomez sur une petite zone (moins de tuiles à lire).
* En réseau d’entreprise, un proxy peut ralentir les **requêtes HTTP Range**.

---

## 5) Ce qui se passe « sous le capot »

### a) Streaming partiel (accès par morceaux)

Le viewer (web/QGIS) ne télécharge que **les parties utiles** du COG (tuiles visibles, niveau de zoom courant) via des requêtes **HTTP Range** (réponses *206 Partial Content*).

### b) Pyramides d’aperçus (overviews)

Le COG embarque des versions **basse résolution**. Dézoomé → on lit les overviews (rapide) ; zoomé → on lit des tuiles plus détaillées.

### c) Tuiles internes

Les pixels sont rangés **par blocs** (tuiles). Le client demande **seulement** les blocs qui couvrent la fenêtre d’affichage.

### d) IFD (Image File Directory)

Une « **table des matières** » au début du fichier indique **où** se trouvent tuiles et overviews. Le client la lit d’abord pour viser ensuite **les octets utiles**.

> 🎯 Idée à retenir : *COG = même GeoTIFF, mieux rangé pour permettre au web (et QGIS) de ne lire que l’essentiel, quand il le faut.*

---

## 6) (Option) Prévisualiser dans le STAC Browser

Certains STAC Browsers offrent une **Preview** cartographique d’un Item via un tiler serveur (tuiles PNG/JPEG). C’est pratique, mais différent de l’ouverture directe du **COG** (ici c’est le serveur qui « cuisine » les tuiles).

---

## 7) Vérifications & questions rapides

1. Que contient un *Item* STAC ?
2. Pourquoi `TCI.tif` est idéal pour débuter ?
3. Citez **deux** mécanismes internes d’un COG qui rendent le streaming partiel possible.
4. Comment ajoute‑t‑on un COG **par URL** dans QGIS ?

---

## 8) Dépannage

* **Rien ne s’affiche (Web)** : problème **CORS** côté serveur ; essayez un autre `TCI.tif` (bucket `sentinel-cogs`).
* **Rien ne s’affiche (QGIS)** : vérifiez l’URL, la connexion, ou testez un autre COG public ; certains serveurs exigent HTTPS.
* **Image grise** : c’est sans doute un raster **mono‑bande** ; appliquez une palette (Pseudocolor) et réglez Min/Max.

---

## 9) Récap en une phrase

**STAC** sert à **trouver** les bonnes scènes ; **COG** permet de les **ouvrir instantanément par URL**, en ne lisant que ce qui est nécessaire (tuiles/aperçus) grâce à l’**IFD**.
