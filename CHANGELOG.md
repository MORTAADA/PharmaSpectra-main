# Historique des versions

## PharmaSpectra 3.0.0 — 26 novembre 2026
- Ajout d'une visionneuse locale pour agrandir les images spectrales.
- Zoom par boutons et molette, déplacement par glisser-déposer, téléchargement de la figure.
- Ajout d'un tableau de lecture guidée pour les bandes IR du paracétamol, selon les annotations du PDF fourni (page 2).
- Conservation des images originales et des limites de provenance scientifique.
- Aucune donnée numérique expérimentale artificielle ajoutée.

## 3.0.0 — Extension de la base PDF à 20 molécules
- Conservation des trois fiches déjà présentes.
- Ajout de 17 molécules à partir de `PharmaSpectra_base_v6_verifie.pdf` uniquement.
- Ajout des références locales aux pages du PDF pour structure, UV, IR, RMN 1H et RMN 13C.
- Conservation du texte extrait des pages source dans chaque enregistrement spectral (`published_data_text`).
- Synchronisation de `data/molecules.json` et `database/pharmaspectra.db`.
- Aucune valeur spectrale ou donnée d’identification absente du PDF n’a été inventée.

## 3.0.1 — Correction de l'affichage des structures et spectres
- Extraction et recadrage individuel des 17 structures moléculaires ajoutées depuis les pages originales du PDF.
- Séparation des figures UV-Visible, IR, RMN ¹H et RMN ¹³C dans des fichiers locaux distincts pour les 17 nouvelles molécules.
- Correction de l'affichage des formules moléculaires (indices chimiques HTML rendus correctement).
- Correction de l'état de repli des images 2D : le message d'indisponibilité reste masqué lorsque l'image est chargée.
- Synchronisation des chemins d'images dans la base SQLite.
- Les figures restent des reproductions recadrées du PDF, pas des données numériques reconstituées.

## 3.0.2 — 2026-12-29
- Correction globale du dimensionnement des images de structures pour conserver leur ratio et afficher chaque structure en entier dans sa carte.
- Correction du dimensionnement des figures UV, IR et RMN afin d'éviter les débordements et les découpes dans les cartes spectrales.
- Suppression des hauteurs minimales forcées sur les images, qui pouvaient provoquer un cadrage incorrect selon les proportions propres à chaque composé.
- Ajustements responsives pour les écrans de bureau, tablettes et mobiles.


## 3.0.4 — cadrage individuel des 20 structures
- Ré-extraction des 20 structures depuis les pages sources du PDF, avec bornes calculées entre les libellés « Structure » et « UV ».
- Chaque structure dispose désormais d’un fichier autonome dans `assets/pdf-reference/structures/`.
- Les formules, liaisons, atomes et annotations stéréochimiques sont conservés ; les titres et graphiques UV ne sont pas inclus dans les images de structure.
- Cadrage adaptatif `object-fit: contain` et cache-busting des images pour éviter l’ancien rendu navigateur.
