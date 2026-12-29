# Joursac — proposition de site internet pour la commune

Proposition de site internet pour la commune de Joursac (Cantal, 15170), sur le modèle du site de
[Saint-Bonnet-de-Condat](https://saint-bonnet-de-condat.fr/), publiée avec GitHub Pages :
https://victorleblondd.github.io/joursac/

La commune n'a pas de site internet à ce jour. Tant que la mairie n'a pas adopté la proposition
(`proposition: true` dans `_config.yml`), chaque page affiche un bandeau « Proposition de site internet »,
le site n'est pas référencé par les moteurs de recherche et les mentions légales sont au nom de l'auteur
de la proposition.

GitHub construit le site automatiquement (Jekyll) à chaque modification de la branche `main`.
Aucune installation n'est nécessaire.

## Sources des contenus

- Les informations publiées par la mairie (relevées le 29 décembre 2026) : avis, affichage légal, coordonnées et horaires ; l'annuaire de l'administration Service-Public (fiche modifiée le 26 octobre 2026).
- Le Répertoire national des élus (version du 20 novembre 2026) : le conseil municipal élu le 15 mars 2026 et le délégué au conseil communautaire ; la base nationale des intercommunalités (Banatic) : les groupements dont la commune est membre.
- L'Insee (population municipale 2025), le Journal officiel et le répertoire Sirene (associations), l'API Découpage administratif (superficie, communes voisines), l'IGN (altitude du bourg), OpenStreetMap (hameaux) et Wikipédia (altitudes extrêmes, nom occitan).
- La base Mérimée du ministère de la Culture (château de Mardogne PA00093521, dolmen de Recoules PA00093522, porte de la chapelle PA00093523, église Saint-Étienne PA00093763) et la Fondation du patrimoine (église de Recoules).
- Déribier du Châtelet, *Dictionnaire statistique du département du Cantal*, 1824, p. 133-134 ; Émile Amé, *Dictionnaire topographique du département du Cantal*, 1897, p. 259 ; Pierre Marty, « Flore miocène de Joursac (Cantal) », *Revue de la Haute-Auvergne*, 1903 ; les musées d'Aurillac.
- L'office de tourisme Hautes Terres Tourisme (village, boucle de la tour de Mardogne, La Barajade, GAEC Chèvrerie Maury, bureaux) et le site de la Fromagerie de la Brugerve.
- Hautes Terres Communauté (déchets, déchetteries, urbanisme, transport à la demande), France Services, Santé.fr (pharmacie), l'annuaire de l'éducation, la Région Auvergne-Rhône-Alpes (trains et cars) et VigiEau (sécheresse, consulté le 29 décembre 2026).

## À confirmer avec la mairie

- **Adresse de la mairie** : « Le Bourg » d'après la mairie et Service-Public ; la base Banatic indique « 10 rue des Chaumettes ».
- **Orthographe des noms des élus** : le Répertoire national des élus les donne sans accents (par exemple Pelissier ou Pélissier).
- **Plan de financement de l'église de Recoules** : le document porte à la fois « HT » et « TTC » ; le site donne le total de 153 717 € sans préciser.
- **Église de Recoules** : Sainte-Marie-Madeleine d'après la Fondation du patrimoine, Saint-Joseph d'après OpenStreetMap ; avancement des travaux.
- **Associations actives** : le site cite les trois associations sans dissolution connue et encore au répertoire Sirene (Les Chaumettes en fête, Les Amis de l'église de Recoules, l'ACCA). Le comité des fêtes n'y figure pas : sa dissolution est parue au Journal officiel du 26 octobre 2021. À demander : un nouveau comité, Saint-Étienne de Joursac (patrimoine, 1998), le Club de Mardogne (1982), l'association des ayants droit et habitants de Recoules (2014).
- Les jours de vente des producteurs, la location La Barajade, l'école et le collège de rattachement.

## Ajouter un avis « Infos & Alertes »

1. Ouvrir `_data/infos_alertes.yml` et copier le modèle (en tête du fichier) **tout en haut de la liste** :
   date, type (`alerte` ou `info`), thème (`eau`, `travaux` ou `vie`), titre, résumé, et le texte de l'avis.
2. Si l'avis est une affiche : déposer le PDF dans le dossier `documents/infos-alertes/`, nommé
   `AAAA-MM-JJ-sujet-court.pdf` (sans accents ni espaces), indiquer son nom dans le champ `pdf`
   et recopier toutes ses informations dans le champ `texte`.

L'avis apparaît alors sur la page Infos & Alertes et, s'il fait partie des trois plus récents, sur l'accueil.
Une alerte récente s'affiche aussi en bandeau rouge sur l'accueil pendant 3 jours
(ou jusqu'à la date indiquée dans `bandeau_jusquau`).

**Affiche disponible en ligne (image ou PDF) :** au lieu de déposer le fichier, ajouter une ligne
`adresse  documents/infos-alertes/AAAA-MM-JJ-sujet.pdf` dans `outils/fichiers-a-recuperer.txt`.
GitHub télécharge le fichier, convertit une image en PDF A4 et l'ajoute au site
(`.github/workflows/recuperer-fichiers.yml`). Plusieurs images séparées par `|` donnent un PDF de plusieurs pages.
Les affiches où figurent des personnes restent en texte, sans PDF.

## Ajouter une séance du conseil municipal

Ouvrir `_data/elus.yml` et remplacer `seances: []` par la séance (modèle dans le fichier) : date, date affichée
et points de l'ordre du jour. Les séances suivantes s'ajoutent **en tête de la liste**. Elles apparaissent sur la
page Conseil municipal (`/conseil-municipal/#seances`).

## Ajouter un rendez-vous à l'agenda

Ouvrir `_data/agenda.yml` et ajouter le rendez-vous à sa place, dans l'ordre chronologique : date, date de fin
(facultative), date affichée, titre, détail et lieu (facultatifs). Tant que la liste est vide (`[]`), remplacer
cette ligne par le rendez-vous. Les six prochains rendez-vous s'affichent sur l'accueil (la rubrique n'apparaît
que s'il y en a), tous sur la page Vie locale ; un rendez-vous passé disparaît tout seul le lendemain.

## Ajouter un document à l'affichage légal

1. Déposer le PDF dans le dossier `documents/affichage-legal/`, nommé `AAAA-MM-JJ-sujet-court.pdf`
   (ou ajouter son adresse dans `outils/fichiers-a-recuperer.txt`).
2. Ouvrir `_data/affichage_legal.yml` et copier le modèle **en tête de la liste `documents`** :
   date de publication, type (`compte-rendu`, `deliberation`, `proces-verbal`, `convocation`,
   `arrete-municipal`, `arrete-prefectoral` ou `divers`), numéro (facultatif), titre, nom du PDF,
   et le texte du document quand le PDF est un scan.

Les filtres par type apparaissent à partir de deux documents. Les années proposées se règlent
dans le même fichier (`annees`) ; le filtre « Année » n'apparaît qu'à partir de deux années.

## Photos de l'accueil

Le bandeau de l'accueil fait défiler trois photos (`index.html`, section `heros`) : la tour de Mardogne, la mairie
et le dolmen de Recoules. Le cadrage de chaque photo se règle dans `assets/css/site.css` (`.heros-diapo--…`).
Le défilement s'arrête avec le bouton pause, au survol, et d'office si le visiteur a demandé moins d'animations.

## Sécheresse

Les encadrés « Sécheresse » (pages Infos & Alertes et Vie pratique) se règlent dans `_data/secheresse.yml` :
`actif: true` avec le niveau et l'arrêté en vigueur (d'après vigieau.gouv.fr), `actif: false` quand les
restrictions sont levées (situation au 29 décembre 2026).

## Publier une version (Release)

Pour marquer une version importante, ajouter un fichier `outils/versions/vX.Y.Z.md`
(par exemple `v1.0.0.md`) : titre, commit marqué, puis les notes.
GitHub crée alors la Release correspondante (`.github/workflows/publier-version.yml`).

## Modifier les informations

| À modifier | Fichier |
|---|---|
| Adresse, téléphone, courriel, horaires de la mairie | `_data/mairie.yml` |
| Maire, adjoints, conseillers, séances du conseil | `_data/elus.yml` |
| Rendez-vous | `_data/agenda.yml` |
| Menu principal | `_data/navigation.yml` |
| Bandeau d'annonce temporaire de l'accueil (texte, dernier jour d'affichage) | `_data/annonce.yml` |
| Encadrés « Sécheresse » (afficher ou masquer, niveau, arrêté) | `_data/secheresse.yml` |
| Pages | `mairie.html`, `vie-pratique.html`, `vie-locale.html`, `decouvrir.html`… |
| Apparence | `assets/css/site.css` (augmenter le numéro `?v=` dans `_includes/head.html` à chaque changement) |
| Proposition / site adopté par la commune | `_config.yml` (`proposition`) |

## Le jour où la mairie adopte le site

1. Dans `_config.yml`, passer `proposition` à `false` (le bandeau disparaît, le site devient référençable
   et les mentions légales passent au nom de la commune).
2. Avec un nom de domaine (au nom de la mairie) : ajouter un fichier `CNAME` contenant le domaine, mettre `url`
   sur `https://le-domaine.fr` et `baseurl` sur `""`, puis configurer la zone DNS (comme pour Saint-Bonnet-de-Condat).

## Organisation

- `_layouts/` : gabarits communs des pages
- `_includes/` : éléments réutilisés (avis, agenda, horaires, icônes, dates en français)
- `assets/images/` : photos (tour de Mardogne, mairie, dolmen, église) et blason du Cantal
- `documents/infos-alertes/` : avis en PDF
- `documents/affichage-legal/` : documents de l'affichage légal en PDF

## Crédits

- Photographies de la tour de Mardogne : Olivier1105, Wikimedia Commons ([vue générale](https://commons.wikimedia.org/wiki/File:Ch%C3%A2teau_de_Mardogne_vue_g%C3%A9n%C3%A9rale.JPG), [vue rapprochée](https://commons.wikimedia.org/wiki/File:Ch%C3%A2teau_de_Mardogne_vue_rapproch%C3%A9e.JPG)), licence CC BY-SA 3.0, images réduites.
- Photographie de la mairie : Pymouss, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Joursac_-_mairie_20200809.jpg), licence CC BY-SA 4.0, image réduite.
- Photographie du dolmen de Recoules : Olivier1105, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Dolmen_de_Recoules.JPG), licence CC BY-SA 3.0, image réduite et, sur l'accueil, recadrée.
- Photographie de l'église Saint-Étienne : Olivier1105, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Joursac_Fa%C3%A7ade_de_l%27%C3%A9glise_Saint-Etienne.JPG), licence CC BY-SA 3.0, image recadrée et réduite.
- Blason du Cantal : dessin de Gretaz et contributeurs (Wikimedia Commons), licence CC BY-SA 3.0, image adaptée.
