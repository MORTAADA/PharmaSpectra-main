# PharmaSpectra 3.0 — Bibliothèque spectroscopique locale

Application web statique en français. Le catalogue JSON et la base SQLite contiennent 20 molécules : les trois fiches initiales sont conservées et les 17 autres ont été ajoutées à partir du PDF `docs/PharmaSpectra_base_v6_verifie.pdf`.

## Source et intégrité scientifique

- Les informations des 17 nouvelles fiches proviennent exclusivement du PDF fourni : nom, formule, masse molaire, nom IUPAC, figures et tableaux spectroscopiques disponibles.
- Les pages originales du PDF sont conservées comme références dans `assets/pdf-reference/`. Les structures et chaque modalité spectrale des 17 nouvelles molécules sont aussi recadrées individuellement dans `assets/pdf-reference/structures/` et `assets/pdf-reference/spectra/`.
- Le texte extrait des pages sources est conservé dans `published_data_text` pour permettre la consultation des données publiées sans ressaisie ni extrapolation.
- Le PDF précise que les spectres sont simulés, que les intensités UV sont relatives, que les bandes IR sont principales et schématiques, et que les déplacements/attributions RMN restent à vérifier. PharmaSpectra conserve ces avertissements.
- Aucun numéro CAS, solvant, pic ou valeur spectrale absent du PDF n’est complété depuis une source externe.
- Lorsqu’une modalité spectroscopique n’est pas fournie dans le document pour une molécule, elle n’est pas inventée.

## Base de données locale

- `data/molecules.json` : catalogue source consommé par l’application.
- `database/pharmaspectra.db` : base SQLite synchronisée avec les 20 molécules et leurs spectres/références locales.
- IndexedDB du navigateur (`pharmaspectra`) : copie persistante du catalogue et stockage local des spectres importés par l’utilisateur.

## Lancement

```bash
python3 -m http.server 8000
```

Ouvrir ensuite `http://localhost:8000`. La consultation des fiches et ressources de référence ne nécessite aucune connexion Internet.

## Fonctionnalités conservées

- Recherche par nom, synonyme, formule ou identifiant.
- Fiches moléculaires et composition chimique, avec formules affichées en indices chimiques.
- Consultation et agrandissement des figures UV-Visible, IR, RMN ¹H et RMN ¹³C séparées, sans mélange avec l’image de structure.
- Import de spectres JCAMP-DX, CSV, TSV et TXT.
- Stockage local via IndexedDB et export JSON.


### Structures moléculaires — version 3.0.4
Les 20 images de structure sont des recadrages autonomes des pages correspondantes du PDF source. Elles sont stockées dans `assets/pdf-reference/structures/` et affichées avec conservation des proportions (`object-fit: contain`) afin de garder toute la structure visible.
